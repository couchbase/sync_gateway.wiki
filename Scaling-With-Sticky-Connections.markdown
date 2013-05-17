Jens Alfke

## Introduction

This is an alternate proposal for making the sync gateway scaleable. The basic idea is to devolve assignment of sequence numbers (and maintenance of channel logs) to individual nodes. We then assign each individual client instance to a specific gateway node, and try whenever possible to direct requests from a client to its assigned node.

## Motivation

Let's imagine we were going to implement this with CouchDB. Regular CouchDB clustering is shared-nothing: nodes interact only by replicating data with each other. So set up a star topology with a central "truth" server, and a cluster of child servers that all replicate bidirectionally with it. Client apps then replicate with the child servers. 

Each client should try to reconnect to the same child server whenever possible, since it'll already have a saved checkpoint with it and won't have to start the replication from sequence zero. But if it has to connect with a different one, it can sync with it too, at some performance penalty the first time.

This isn't optimal, for a lot of reasons. The central server's going to be very busy replicating every revision to and from all the child servers. And every child server ends up with its own replica of the entire database -- this magnifies the disk storage required, and can make it take a long time for a newly-added node to come up to speed.

So let's imagine we store the document bodies only on the central server. The child servers still store the metadata (the by-ID and by-sequence indexes) but no bodies; when they need a body they query the central server for it. That greatly reduces the disk overhead.

Now let's make the central server a Couchbase cluster instead of a CouchDB server. It doesn't support CouchDB-style replication anymore, but it has a Tap feed. We can pretty much do what replication would do by having the child servers add documents directly to the central one, and watch its feed and add new revisions to their metadata.

We now have a very high-performance central Couchbase server/cluster handling the data, and a number of nearly-independent child servers talking to clients. The child servers will listen to the central server's Tap feed, and will query individual documents when they need to relay their contents to a client. The only time a child node needs to run a Couchbase view query is to get historical data to populate its indexes when it first comes up.

So those child nodes are our sync gateways: they're sort of shell CouchDBs whose only local storage is a group of indexes that assign sequence numbers to documents.

## Gateway Design

A gateway server is similar to the current sync gateway implementation, except that its `channels` view index isn't stored in Couchbase, but locally. (It might use CBGB for this.) The data documents in Couchbase don't store sequence numbers anymore.

### Database Listener

The gateway has a listener module that monitors the Couchbase server's tap feed for new revisions (changes to data documents). When it receives such a notification, it:

1. Gets the revision ID and list of channels (which are contained in the document body, already sent in the feed)
2. Generates a sequence number by incrementing a persistent local counter
3. Adds the revision to its local by-sequence index, remembering the (docID, revID) tuple as the value of the mapping
4. For each channel this revision is in, appends the sequence number to its channel log.
5. Posts a local notification of some sort announcing the new revision, so that any waiting `_changes` feed handlers can send info about it.

### Writing To The Database

Adding a revision to a document works the same way it does today. The gateway directly modifies the document in the Couchbase bucket, of course using CAS to avoid races. The main difference is that the document metadata no longer contains a sequence number.

### Format Of Sequences

Since different gateway nodes have incompatible sequence numbering, we have to ensure that if a client that's been replicating with one node now connects to a different node, the incompatibility is detected. To do this, we generate the public sequence IDs (shared with clients via the `_changes` feed) by tagging the sequence number with a node-specific ID. This could be a UUID, or something shorter as long as it's guaranteed that no two nodes in the cluster will ever have the same ID. The sequence ID is then some ASCII encoding of the tuple (_gatewayID_, _sequenceNumber_).

If a gateway's `_changes` handler ever receives a sequence ID (in the `?since` parameter) whose _gatewayID_ doesn't match its own ID, it ignores the sequence ID and generates the feed as though the client hadn't sent one, i.e. starting from sequence 1.

As another check for the same situation, we can make `_local` document storage be per-gateway. The client already stores a checkpoint in such a document on the server, and at the start of replication it tests whether it matches its own saved checkpoint. If the client were routed to a different gateway node, this document wouldn't exist (or would be an older copy), resulting in a mismatch. The client would then restart from sequence 1.

### Sequence Index Storage

As described above, each gateway node needs its own local by-sequence index, which maps local sequence numbers to (docID, revID) tuples. As in CouchDB, every time a new sequence is added, the old sequence for the same document has to be removed. (This may necessitate also keeping a docID-to-sequence index.)

We also need an index for every channel. These have the same job as the main by-sequence index, they're just subsetted to only the documents/revisions assigned to that channel. They can be lighter-weight, though, because they only need to store the sequence numbers, with no values (those can be looked up from the main by-sequence index.)

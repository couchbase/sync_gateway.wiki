## Problem

After a user is granted access to a pre-existing channel, her client's existing pull replications need to catch up by downloading all the documents in that channel. The regular CouchDB-style `_changes` feed  doesn't handle this, because it represents a strictly chronological view of database history (i.e. ordered by sequence number.) It won't go "back in time" to send the client info about documents whose sequences predate the last replication checkpoint.


## Solution

I decided against mechanisms that require client support, because it's useful to keep the existing CouchDB replication protocol (and besides, the replication code in Couchbase Lite is complex enough as it is.) For instance, one idea was to have the client keep track of what channels are available, and start a new replication to catch up on newly-granted channels. This would have required creating some kind of higher-level replication manager that could keep track of multiple replication instances as belonging to the same sync.

Instead, the implementation is entirely in the Gateway. It will pro-actively include in the changes feed the earlier documents that the client needs. Here's how:

1. The set of available channels for a user now tracks the sequence number at which each channel became available. For example, if 'alice' was granted access to channel 'chat-xyz' by a document whose revision has sequence 192, then 'alice's channel ACL will include an entry like `{"chat-xyz": 192}` to record when she got access to it.
2. The code for the changes feed looks at the request's `since` parameter (i.e. what sequence to start after) and compares it to the sequence when each requested channel became available. If the channel's availability sequence is greater than the `since` sequence, the documents in that channel are looked up starting from sequence 1 rather than the `since` value. Those documents are then merged chronologically into the rest of the feed output as usual.

## Issues

My concern with this algorithm was scalability: whether it would break down once we change the gateway's architecture to make it clusterable. The algorithm relies on sequences being comparable and monotonically increasing. This is true of the integers currently used, but isn't true in clustered versions of CouchDB like BigCouch and Cloudant. Those systems use sequences that are in effect vector-clocks combining the local sequence numbers from multiple nodes in the cluster. Vector clocks can't be uniquely ordered.

I took some time to think about this and realized that sequences only matter _as they're seen by a specific user_. That is, different users don't have to see the same sequence numbers, as long as each users' numbering stays consistent. This means that if a user account is assigned to a specific gateway node, that node can make up its own local sequence numbers and use them with its users.

Since the sequence numbers used by the changes feed as described here are always associated with a specific user, it's OK to use these local integers.

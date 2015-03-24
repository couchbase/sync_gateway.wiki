#Performance of current in memory channel cache

Currently every Sync Gateway (ver<=1.0.4) instance in a cluster builds a cache of the sequence ID's in all channels in memory.

This imposes a high memory footprint on every Sync gateway instance and limits the ability of an SG cluster to scale out.


#Distributed Cache Proposal
This page captures the design notes for a proposed alternative distributed cache design.

The goal of the distributed cache is to remove the need for every SG node in a cluster to store a cache  all of an applications channels. This should then allow SG to scale out to support any number of required users.

A POC based on these design notes is being developed to test the viability and performance of the distributed cache vs the current in memory model.

##Distributed cache storage
The distributed cache will be stored in Couchbase Server, using a Couchbase bucket.
The advantage of using a Couchbase bucket is that the cache is persistent, which means that there is near zero cache warmup time required on a system startup. A Couchbase bucket can replicate cache data across a CBS instances, so that the cache will not become a single point of failure within a sync gateway cluster.

##Data Model

The cache contains one or more channel caches, each channel cache contains the set of sequence ID's that are in that channel. A sequence ID either represents either a document revision being added to the channel or a document revision being remove from the channel.

The cache for a single channel may consist of a single document or may be split into multiple documents, depending on the implementation chosen.

For each sequence ID a separate document contains the details of the document revision (or revisions) referenced by that sequence.

For each channel a separate document stores a counter for the channel, this is stored externally to the channel cache to reduce contention when accessing the counter.

##Document Naming

Channel Cache document represent the set of sequence ID's in the channel, a channel cache may consist of one or more blocks. Block numbers start at '0'.

_cache:[channel name]:block[n]

Sequence documents contain references to the document RevID's referenced by the sequence. Depending on the implementation a sequence ID can either represent a single or multiple RevID's. If a sequence ID only represents single RevID then the document name will only contain the sequence ID, if a sequence ID represents multiple RevID's then the document name will include the channel name as well. This is required as not all the RevID's represented by a sequence ID will be in the same channel set.

_cache:seq:[sequence number]
_cache:seq:[channel name]:[sequence number]

The channel counter document format is as follows

_cache_count:[channel name]

##Cache Implementation options
###Single cache document per channel, with sparse sequence entries.

This implementation uses a single document for each channel cache, the cache will be limited to a maximum file size of 20MBytes.

When the file limit is reached, the lowest sequence ID's will be removed, sync Gateway will then have to retrieve these low sequence ID's using a CBS view query.

In this implementation Sync Gateway takes on responsibility for the following cache operations:

Inserting out of order sequence ID's
Compaction of removed sequence ID's
Contention of multiple cache writers 

There is a good description of how to store a mutable set in memcached, which is append only and implements compaction on read [here](http://blog.couchbase.com/maintaining-set-memcached).


###Multiple cache documents per channel, linked list/array hybrid, with contiguous (dense) sequence entries.
This implementation uses multiple documents for each channel cache, there is a root document for each channel that provides cache metadata and a reference to the next cache document. The last document has a null reference to the next document to indicate that the end of the cache has been reached.

This model is based on a singly linked list, with a prefix sentinel document.

Each cache document consist of an array of contiguous sequence ID's, sequence ID values values consist of two bits:

Bit 1 indicates the absence or existence of the sequence in the channel

0: This SequenceID does not exist in this channel

1: This Sequence ID does exist in this channel

Bit 2 indicates whether this sequence represents an addition to the channel or a removal from the channel.

0: Document has been added at this sequence ID

1: Document has been removed at this sequence ID

The size of the cache documents can be configured for optimal overall performance, e.g. more smaller docs may perform better during high load read write operations.

The size of the cache documents is stored in the header document for the cache.

A basic implementation would use enough documents to store all the possible sequences in a channel regardless if the sequences exist in the channel or not.

Various optimisations are possible.

If none of the sequence ID's in a single channel cache document are in the channel, then that document can be ommitted, the previous document's forward reference would simply point to the next populated block.

The total number of sequence ID's stored in a channel cache could be capped, in this case once the limit was reached cache documents at the beginning of the cache are removed and the forward reference in the root document updated to point to the first populated cache document.

There is no need for compaction as sequenceID's always exist in the contiguous cache documents, but documents with no sequenceID's set can be removed from the linked list.

Readers can efficiently start read sequence ID's that start after their since value, as they can seek to the since sequenceID with minimal reads.

Writers can efficiently write out of order sequenceID's, as they can seek to where the sequenceID must be inserted with minimal reads.

#Other Options

##Hybrid channel cache designs
Alternative approaches might combine features from the two implementations described above.
As an example a single document cache, with non-sparce sequenceID's using append only writes.


##Using Couchbase Server secondary indexes to replace the channel cache.

Theoretically secondary indexes should out perform the document based cache implementations for high load scenarios as indexes can be traversed on the server without the need to transfer data to the client.

We need to explore whether a secondary index can be built that has the functionality to support the channel cache.
#Performance of current in memory channel cache

Currently every Sync Gateway (ver<=1.0.4) instance in a cluster builds a cache of the sequence ID's in all channels in memory.

This imposes a high memory footprint on every Sync gateway instance and limits the ability of an SG cluster to scale out.


#Distributed Cache Proposal
This page captures the design notes for a proposed alternative distributed cache design. The goal of the distributed cache is to remove the need to every SG node in a cluster to store a cache of all applications channels. This should then allow SG to scale out to support any number of required users.

A POC based on these design notes is being developed to test the viability and performance of the distributed cache vs the current in memory model.

##Distributed cache location
The distributed cache will be stored in Couchbase Server, using a Couchbase bucket.
The advantage of using a Couchbase bucket is that the cache is persistent, which means that there is near zero cache warmup time in the event that there is a complete system failure. The Couchbase bucket can also be configured to replicate cache data, this means that the cache will not become a single point of failure within a sync gateway cluster.

##Data Model

_cache:seq:[sequence number]
_cache:seq:[channel name]:[sequence number]
_cache:[channel name]:block[n]
_cache_count:[channel name]


##Single cache document per channel, sparse entries.

Can hold capped number of cache entries in maximum file size of 20Meg
When limit is reached, remove lowest sequence ID's, these must be retrieved by CBS view query.

Application takes on responsibility of managing cache entries:

Inserting out of order sequence ID's
Compaction of removed sequence ID's
Contention of multiple cache writers 

There is a good description of how to store a mutable set in memcached, which is append only and implements compaction on read if necessary.

(http://blog.couchbase.com/maintaining-set-memcached)


##Multiple cache documents per channel, using linked list/array hybrid.

Can hold all sequence ID's for a channel
Channel cache is stored in a number of file chunks, these may be 20Meg or smaller
A chunk has a fixed size header, which stores a references to the next chunk (linked list)
Chunks consist of an array of contiguous sequence ID's, sequence ID values may be null or set to a document reference.
Chunks that contain all null values are not stored in CBS
No need for compaction
If you want to cap the total number of sequences, early chunks are simply removed and the linked list references updated.
Readers only need to read sequences that start after their since value.

For both scenarios sequenceID's should optionally point to multiple Document RevID's

#Other Options

##Using a set for the channel cache elements


##Using secondary indexes to replace the channel cache.

Theoretically secondary indexes should out perform the chunked cache implementation for high load scenarios as the index can be traversed on the server without the need to transfer chunks to the client.

We need to explore whether a secondary index can be built that has the functionality of the chucked cache.



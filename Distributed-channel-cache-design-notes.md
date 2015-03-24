#Performance of current in memory channel cache

Currently every Sync Gateway (ver<=1.0.4) instance in a cluster builds a cache of the sequence ID's in all channels in memory.

#Distributed Cache Proposal
This imposes a high memory footprint on every Sync gateway instance and limits scale out of 

##Single document per channel, sparse entries.

Can hold capped number of cache entries in maximum file size of 20Meg
When limit is reached, remove lowest sequence ID's, these must be retrieved by CBS view query.

Application takes on responsibility of managing cache entries:

Inserting out of order sequence ID's
Compaction of removed sequence ID's
Contention of multiple cache writers 

##Multiple documents per channel, using linked list/array hybrid.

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
There is a good design for storing a set in memcached, [which is append only and uses compaction]
(http://blog.couchbase.com/maintaining-set-memcached)

##Using secondary indexes to replace the channel cache.

Theoretically secondary indexes should out perform the chunked cache implementation for high load scenarios as the index can be traversed on the server without the need to transfer chunks to the client.

We need to explore whether a secondary index can be built that has the functionality of the chucked cache.




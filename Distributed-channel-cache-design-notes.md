#Performance of current in memory channel cache

Currently every Sync Gateway (ver<=1.0.4) instance in a cluster builds a cache of the sequence ID's in all channels in memory.

This imposes a high memory footprint on every Sync gateway instance and limits the ability of an SG cluster to scale out.


#Distributed Cache Proposal
This page captures the design notes for a proposed alternative distributed cache design.

The goal of the distributed cache is to remove the need for every SG node in a cluster to store a cache  all of an applications channels. This should then allow SG to scale out to support any number of required users.

A POC based on these design notes is being developed to test the viability and performance of the distributed cache vs the current in memory model.

##Distributed cache location
The distributed cache will be stored in Couchbase Server, using a Couchbase bucket.
The advantage of using a Couchbase bucket is that the cache is persistent, which means that there is near zero cache warmup time required on a system startup. A Couchbase bucket can replicate cache data across a CBS instances, so that the cache will not become a single point of failure within a sync gateway cluster.

##Data Model

The cache consists of a set channels each channel contain the set of sequence ID's that are in that channel. A sequence ID either represents either a document revision being added to the channel or a document revision being remove from the channel.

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
This implementation uses multiple documents for each channel cache, each document has a fixed size header, which stores a references to the next cache document. This model is based on a single linked list.

Chunks consist of an array of contiguous sequence ID's, sequence ID values values consist of two bits:

Bit 1 indicates the absence or existence of the sequence in the channel

0: This SequenceID does not exist in this channel

1: This Sequence ID does exist in this channel

Bit 2 indicates whether this sequence represents an addition to the channel or a removal from the channel.

0: Document has been added at this sequence ID

1: Document has been removed at this sequence ID

Can hold all sequence ID's for a channel
Chunks that contain all null values are not stored in CBS
No need for compaction
If you want to cap the total number of sequences, early chunks are simply removed and the linked list references updated.
Readers only need to read sequences that start after their since value.

For both scenarios sequenceID's should optionally point to multiple Document RevID's

#Other Options

##Hybrid approaches
Alternative approaches might combine features from the two implementations describes above.
As an example a single document cache, with non-sparce sequenceID's using append only writes.


##Using secondary indexes to replace the channel cache.

Theoretically secondary indexes should out perform the chunked cache implementation for high load scenarios as the index can be traversed on the server without the need to transfer chunks to the client.

We need to explore whether a secondary index can be built that has the functionality of the chucked cache.
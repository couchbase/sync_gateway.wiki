A **channel-log** is a (Couchbase) document that stores the recent history of a channel. It contains, conceptually, the recent `_changes` feeed entries for that channel: a list of {docid, revid, sequence} tuples. Its timeline needs to extend at least back to the sequence "checkpoint" (the point before which all sequences have been persisted to disk and show up in views), and it will probably go back farther as an optimization.

A changes feed for a channel is generated primarily from the channel-log document. If older entries are needed -- especially in the case where a new client needs to start at sequence 1 -- the gateway runs a view query on the "changes" view as it does today, and merges its output with the channel-log (because the channel-log may contain revisions that haven't been persisted yet.)

## Updating A Log

When a gateway node updates a document, it iterates over all the channels that document is in, and appends a new entry to each channel-log. (Actually it's not purely an append, since old entries may have to be be expired from the beginning. Updates of course need to use CAS.)

## Watching A Log

Gateway nodes use the TAP feed to observe changes in channel logs. When a node is generating a changes feed for a channel, and that channel's log is updated, it reads the document and finds the new entries.

## Questions

* Should the log be sorted by sequence number, or left in the order that the revs were added? Sorting by sequence would make it faster to write the existing part of the changes feed. But in watching-mode, it would make it more difficult to find which entries had been added since the last time you read the log.

## Error Conditions

An error can occur where a document is listed in the channel-log, but is never persisted to Couchbase Server. So the consumers of channel-logs need to be robust against missing data, and should treat the "changes" view for the channel as authoritative for sequences older than the "checkpoint" sequence.

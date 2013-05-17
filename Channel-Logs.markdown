A **channel-log** is a (Couchbase) document that stores the recent history of a channel. It contains, conceptually, the recent `_changes` feeed entries for that channel: a list of {docid, revid, sequence} tuples. Its timeline needs to extend at least back to the sequence "checkpoint" (the point before which all sequences have been persisted to disk and show up in views), and it will probably go back farther as an optimization.

A changes feed for a channel is generated primarily from the channel-log document. If older entries are needed -- especially in the case where a new client needs to start at sequence 1 -- the gateway runs a view query on the "changes" view as it does today, and merges its output with the channel-log (because the channel-log may contain revisions that haven't been persisted yet.)

The channel-log document is updated by the same gateway process that added the associated revision, and it is authoritative for the recent past (changes more recent than the checkpoint sequence). However the view query is authoritative for any changes older than the checkpoint sequence.

When rendering the changes feed, any rows served from the channel-log should be publicized with provisional sequence numbers. Only rows sourced from a view query should have their actual sequence numbers publicized.

## Updating A Log

When a gateway node updates a document, it iterates over all the channels that document is in, and appends a new entry to each channel-log. (Actually it's not purely an append, since old entries may have to be be expired from the beginning. Updates of course need to use CAS.)

The rows in the channel-log are ordered by the order they were appended by sync gateway processes, _not_ by sequence number (it could be possible that these orders will not coincide, or in the case of chunky sequences ("epochs") that sequence numbers won't be unique.) This is important because we might serve sequence 46 to a client, and then have sequence 45 appended to the channel-log. So we need to render the provisional sequences in append order, not sequence order.

In the case where a document has multiple changes in quick succession, we might find things easier if we stick to the pure append logic (because it lets us find where we left off in the list more easily on the second time) compared to if we were to remove earlier entries for that document. We can always suppress all but the last entry for a document. 

## Watching A Log

Gateway nodes use the TAP feed to observe changes in channel logs. When a node is generating a changes feed for a channel, and detects that the channel's log document is updated, it reads the log and finds the new entries. 

(This means the process managing a longpoll or continuous changes connection will need to remember what the last row in the channel-log that was shared was. So maybe this means tracking the {docid, rev} since that will be unique.)

## Questions

* Should the log be sorted by sequence number, or left in the order that the revs were added? Sorting by sequence would make it faster to write the existing part of the changes feed. But in watching-mode, it would make it more difficult to find which entries had been added since the last time you read the log.

## Error Conditions

An error can occur where a document is listed in the channel-log, but is never persisted to Couchbase Server. So the consumers of channel-logs need to be robust against missing data, and should treat the "changes" view for the channel as authoritative for sequences older than the "checkpoint" sequence.

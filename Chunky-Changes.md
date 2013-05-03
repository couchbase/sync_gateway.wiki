The idea is that we make a changes feed where the sequence number doesn't change very frequently. So you might have to relist some docs you already have when you reconnect, but the revs match in the changes feed so no actual docs are copied.

What is this useful for?

* If we want to track sequence numbers with a globally-watch observed-write INCR, it may only roll over a few times a second, regardless of global document write-rate. So the fact that a few writes per channel may share a sequence just means they'll be redundantly checked in the next sync.
* To avoid missing channels on resync, we'll need observe the highest persisted sequence number that is returning from view queries, and mask the output seq number with that until it resolves.

_Jens: I don't think this will work with longpoll mode: client gets the changes feed, server hands it the last dozen or so docs, client finds out it has all of them already, client gets changes feed again, server hands it the same last dozen docs, client has all of them already..._

_Jens: It occurs to me that docs like this might be better entered as issues, so we have a natural way to comment on them. Then we can go to the wiki when we have an actual detailed implementation plan._

[This discussion has moved to an issue](https://github.com/couchbaselabs/sync_gateway/issues/65)
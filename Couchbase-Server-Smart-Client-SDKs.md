The goal is to allow direct access to the underlying data bucket in Couchbase Server. The challenge is that the Sync Gateway imposes some constraints that the Smart Clients do not.

The invariants in the system we want to build:

* Updates made by a smart client aren't readable by mobile clients until they have been processed by a sync function.
* The sync function will eventually run on every document update made by a Smart Client.

There is one restriction on client behavior: they must use JSON documents and may not modify the _sync top-level property.

When the Sync Gateway reads a document that was written by a Smart Client, it will process it with the sync function. Ideally the Sync Gateway can also detect documents written by Smart Clients, via the TAP feed, to minimize latency for updates being available to mobile devices.

The current implementation plan is to acquire a special bit in the protocol (something all other clients will send as zero) and send it as one, and have Couchbase Server persist that as a metadata item.

But we have discussed fallback implementation options that might not require Couchbase Server changes, such as a tag in the _sync field based on the document's content. An integrated solution would be more efficient.


The goal is to allow direct access to the underlying data bucket in Couchbase Server. The challenge is that the Sync Gateway imposes some constraints that clients, both legacy memcached clients and Couchbase clients, do not.

The invariants in the system we want to build:

* Updates made by a smart client aren't readable by mobile clients until they have been processed by a sync function.
* The sync function will eventually run on every document update made by a Smart Client.

There is one restriction on client behavior: they must use JSON documents and may not modify the _sync top-level property.

When the Sync Gateway reads a document that was written by a Smart Client, it will process it with the sync function. Ideally the Sync Gateway can also detect documents written by Smart Clients, via the TAP feed, to minimize latency for updates being available to mobile devices.

The current implementation plan is to acquire a special bit in the protocol (something all other clients will send as zero) and send it as one, and have Couchbase Server persist that as a metadata item.

But we have discussed fallback implementation options that might not require Couchbase Server changes, such as a tag in the _sync field based on the document's content. An integrated solution would be more efficient.

### Open Questions
Q: An existing application, say one written in .NET, may have created these JSON documents mapping from a POCO (plain old C# object).  If the user starts using this with Sync Gateway, a _sync field may be added to the document, but it'll silently be erased when the existing app uses it.  How shall we handle this?  It's not good to ask that .NET user to have to change their application to access their data with Sync Gateway if there is another option.

Q: We went through significant last minute changes before Couchbase 2.0 Beta where we removed _metadata fields.  Why are we re-adding them now?

Q: What is meant by "an integrated solution?"

Q: How can the restriction "they must use JSON documents" be achieved?  A great many applications run on Couchbase Server already and do not use JSON documents.  Perhaps you mean Sync Gateway would work with only those values detected to be JSON?
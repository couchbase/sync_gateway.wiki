The goal is to allow direct access to the underlying data bucket in Couchbase Server. The challenge is that the Sync Gateway imposes some constraints that clients, both legacy memcached clients and Couchbase clients, do not.

The invariants in the system we want to build:

* Updates made by a smart client aren't readable by mobile clients until they have been processed by a sync function.
* The sync function will eventually run on every document update made by a Smart Client.

There is one restriction on client behavior: they must use JSON documents and may not modify the _sync top-level property.

When the Sync Gateway reads a document that was written by a Smart Client, it will process it with the sync function. Ideally the Sync Gateway can also detect documents written by Smart Clients, via the TAP feed, to minimize latency for updates being available to mobile devices.

The current implementation plan is to acquire a special bit in the protocol (something all other clients will send as zero) and send it as one, and have Couchbase Server persist that as a metadata item.

But we have discussed fallback implementation options that might not require Couchbase Server changes, such as a tag in the _sync field based on the document's content. An integrated solution would be more efficient.


## Current Status

Partial support for this has been added (on 2-3 Oct 2013, by commits 5fe3df7 and 4ff817f). So far, other clients can add _new_ JSON documents; they just can't modify existing ones.

You enable this support by adding a new database-level property `"importDocs"` to your config file. If set to `true`, unversioned documents will be detected when the gateway starts up (before it starts serving to clients) and sync metadata will be added. If set to `"continuous"`, the gateway will watch for new documents that don't contain sync metadata, and add it immediately.

If you enable `CRUD` logging (command-line flag `-log=CRUD`), you'll see lines logged when documents are imported.

## Open Questions

Q: An existing application, say one written in .NET, may have created these JSON documents mapping from a POCO (plain old C# object).  If the user starts using this with Sync Gateway, a _sync field may be added to the document, but it'll silently be erased when the existing app uses it.  How shall we handle this?  It's not good to ask that .NET user to have to change their application to access their data with Sync Gateway if there is another option.

A: There's no alternative, unless we make some deep changes to Couchbase Server, because the metadata has to live in the document and we can't recover from a client deleting it.

Followup Response: I believe that the changes (1) aren't so deep and (2) are probably necessary sooner rather than later. 

Q: We went through significant last minute changes before Couchbase 2.0 Beta where we removed _metadata fields.  Why are we re-adding them now?

A: Couchbase's support for document metadata is limited to a few specific fields; there's no place to stuff JSON into it. Also, metadata is stored internally to b-tree nodes so it's very limited in size, while we may need to store a fairly large amount of sync data.

Followup Response: It seems that's mostly a function of implementation, right?  If there has to be a lot of "sync" data, it could live with the document and the info in the b-tree could be a pointer it would seem.

Q: What is meant by "an integrated solution?"

Q: How can the restriction "they must use JSON documents" be achieved?  A great many applications run on Couchbase Server already and do not use JSON documents.  Perhaps you mean Sync Gateway would work with only those values detected to be JSON?

A: Yes, we ignore documents that aren't parseable as JSON. They can co-exist in the same bucket, they just won't be visible to mobile clients.

Followup Response: Seems fair.
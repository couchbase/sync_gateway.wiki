## Design Note
## This page is about implementation, not usage. These features are under development.

Smart Clients are built to connect to a JSON API for cluster configuration information. Smart Clients speak the memcached protocol for document access. Smart Clients can load balance across a cluster or be session bound. Smart Clients will have two modes they might be in.

Customers want to access their data from a traditional web tier. But they are willing to let the Sync Gateway drive their schema and access control.

Currently the Sync Gateway needs to handle all writes. There is bookkeeping and validation it must do (we could move that to the application server as an SDK. We persist the channels for a document onto the document itself, or a metadata field if you want to think about it that way. We also persist user documents with the list of channels each user can access.

So, this system is what you would sync all your mobile clients through. And it handles the data routing and access control.

But the web tier may be read-only against Couchbase Server, with writes through the Sync Gateway. You can do this today by using a CouchDB client against Sync Gateway, but customers want to use the Couchbase SDK for reads and writes.

I'm thinking we need to make it so existing Couchbase Smart Clients can interface with Sync Gateway in 2 modes: 

In mode 1 they see the documents just like a sync client would, with access control applied and validation on writes. In mode 1 the metadata fields are invisible and you can't access user or other sync gateway bookkeeping documents.

In mode 2 they can read the raw underlying documents including the metadata we add about channel membership and access grants. I still think writes should go through the Sync Gateway apparatus. For mode 2 we'd need to ignore/strip metadata fields on writes and have Sync Gateway recreate them according to it's bookkeeping.

## Implementation hints

Some Couchbase Server frontend behavior is implemented in CBGB here...

- [memcached protocol](https://github.com/couchbaselabs/cbgb/blob/master/server.go#L26)
- [couchdb protocol](https://github.com/couchbaselabs/cbgb/blob/master/rest_couch.go#L48)
- [NS protocol](https://github.com/couchbaselabs/cbgb/blob/master/rest_ns.go#L301)

But, cbgb isn't doing a proxy thing (which is what I think what you're looking for).

I did start writing a couchbase proxy/router in 100% golang, but kind of put it on hold to work on cbgb...

  https://github.com/steveyen/grouter

[COUCHBASE_LITE]: https://github.com/couchbase/couchbase-lite-ios
[TOUCHDB]: https://github.com/couchbaselabs/TouchDB-iOS
[COUCHDB]: http://couchdb.apache.org
[COUCHDB_API]: http://wiki.apache.org/couchdb/Complete_HTTP_API_Reference
[COUCHBASE_SERVER]: http://www.couchbase.com/couchbase-server/overview
[WALRUS]: https://github.com/couchbaselabs/walrus
[HTTPIE]: http://httpie.org
[MAILING_LIST]: https://groups.google.com/forum/?fromgroups#!forum/mobile-couchbase
[ISSUE_TRACKER]: https://github.com/couchbaselabs/sync_gateway/issues?state=open
[MAC_STABLE_BUILD]: http://cbfs-ext.hq.couchbase.com/mobile/SyncGateway/SyncGateway-Mac.zip


# Administration Basics

## Command-line arguments

If your configuration file is called config.json just pass it on the command line:

``
$ sync_gateway config.json  
``

## Configuration files

Instead of entering the settings on the command-line, you can store them in a JSON file and then just provide the path to that file as a command-line argument. As a bonus, the file lets you run multiple databases.

Here's an example configuration file that starts a server with the default settings:

    {
        "interface": ":4984",
        "adminInterface": ":4985",
        "log": ["CRUD", "REST"],
        "databases": {
            "sync_gateway": {
                "server": "http://localhost:8091",
                "bucket": "sync_gateway"
            }
        }
    }

If you want to run multiple databases you can either add more entries to the `databases` property in the config file, or you can put each of them in its own config file (just like above) and list each of the config files on the command line.

You can see a more complex [configuration file in the CouchChat-iOS example app](https://github.com/couchbaselabs/CouchChat-iOS/blob/master/sync-gateway-config.json).

**NEXT: [[Channels And Access Control|Channels-Access-Control-and-Data-Routing-w-Sync-Function]]**
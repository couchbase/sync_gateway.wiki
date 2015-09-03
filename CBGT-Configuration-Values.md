
## Configuration Values

Path  | Example Value | Description
------------- | ------------- | -------------
databases/db/feedtype  | DCPSHARD | Valid feed types are TAP, DCP, and DCPSHARD.  To use the distributed index feature, it must be set to DCPSHARD.
databases/db/
  feed_params/max_partitions_per_pindex  | 64 | The size of the "shard" for the DCP vbucket shards.  If you have 1024 vbuckets, and you set max_partitions_per_pindex to 64, you will end up with 16 shards that will spread out across the Sync Gateway nodes.
databases/db/feed_params/num_replicas  | 0 | This feature is not currently supported, however it was left in for possible future testing.  Please ignore it for now and leave it set to 0.
cluster_config/server  | http://localhost:8091 | The URL of the Couchbase Server
cluster_config/bucket  | default | The name of the Couchbase bucket where CBGT can store it's metadata
cluster_config/username  | user | The username for the Couchbase bucket (or blank)
cluster_config/password  | password | The password for the Couchbase bucket (or blank)
cluster_config/data_dir  | /var/lib/sync_dateway/data_dir | The directory where CBGT can persist the node's UDID and other metadata.


## Example config:

```
{
    "interface":":4984",
    "adminInterface":":4985",
    "log":[
        "*"
    ],
    "verbose":"true",
    "cluster_config":{
        "server":"http://localhost:8091",
        "data_dir":"/tmp/sg",
        "bucket":"default"
    },
    "databases":{
        "db":{
            "feed_type":"DCPSHARD",
            "feed_params":{
                "max_partitions_per_pindex":64,
                "num_replicas":0
            },
            "server":"http://localhost:8091",
            "revs_limit":300,
            "users":{
                "GUEST":{
                    "disabled":true,
                    "admin_channels":[
                        "*"
                    ]
                }
            },
            "bucket":"default",
            "channel_index":{
                "server":"http://channel_index@localhost:8091",
                "bucket":"channel_index",
                "writer":true
            }
        }
    }
}
```

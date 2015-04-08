#Motivation
There are a number of use cases where Admins are currently required to restart a Sync Gateway instance. These design notes capture how Sync Gateway will be updated so that these use cases can be completed without restarting Sync Gateway.

#Use Cases
1. Admins wish to create new databases in an 'offline' state so that users can not immediately access the DB.

2. Admins want to take a DB offline on one or more Sync Gateway instances without affecting the other DB's on those instances.

3. It is possible for the TAP feed from Couchbase Server to become unavailable to a Sync Gateway instance, this results in no further entries appearing in the SG _changes feeds.

Sync Gateway should determine when this situation is non transient and take the affected DB's offline.

#Requirements

##Online/Offline operations must be Idempotent 

Operations called on the REST API during DB state transitions should be rejected with appropriate return code.

Bringing it online

If we discover that it was soft offline, i.e. lost TAP feed then will require a hard take offline first.

We will explicitly reload config for specific DB instance as it is being brought online

Some operations may be supported while a DB is offline.


Get DB config via REST API, add an “offline”:true/false to response.

Will want to be able to pass “offline”:true to REST API “createDB” so that it is initially offline.

PUT new config to DB (not persisted yet, there is an existing ticket)

_resync: DB Should be offline when calling a resync, error if DB is online when calling _resync.

State machine, taking offline disconnects from backing store, but _resync requires a connection to underlying bucket, REST operations remain offline.

After _resync return to previous state.


##Taking a DB offline.

When a DB is being taken offline the following actions must be taken

1. New REST calls on the DB are blocked and an appropriate status code returned.

2. In progress _changes feeds against the DB will be terminated and an appropriate status code returned.

3. In progress _all_docs calls against the DB will be terminated and an appropriate status code returned.

Optionally when a DB is being taken offline all open requests against the DB would be terminated and and the appropriate error codes returned to the client. The current architecture may not easily support this,implementation will depend on the estimated level of effort. 


##Auto detect TAP feed offline

Currently the SG detects when the TAP feed is not available but takes no action, Sync Gateway should differentiate between transient issues and service impacting issues with loosing the TAP feed.

Once Sync Gateway determines that the loss of the TAP feed is impacting service availability it should automatically take all affected DB's offline following the standard offline operation semantics described above.

See ticket #.


##Web Hooks

New Bucket level events should be added to WebHooks, these could be used to trigger changes to external systems such as load balancers.

##Logging

Additional logging should be added for the online/offline operations, these should be logged at level 'WARNING' as these operations can impact service availability.


#Additional Actions

##Documentation

Update Best Practices Guid
Update Developer Portal Docs

##Tickets

Add a reload config operation to the REST API, to reload all config for the SG instance.

#Motivation
There are a number of use cases where Admins are currently required to restart a Sync Gateway instance. These design notes capture how Sync Gateway will be updated so that these use cases can be completed without restarting Sync Gateway.

#Use Cases
1. Admins wish to create new databases in an 'offline' state so that users can not immediately access the DB.

2. Admins want to take a DB offline on one or more Sync Gateway instances without affecting the other DB's on those instances.

3. It is possible for the TAP feed from Couchbase Server to become unavailable to a Sync Gateway instance, this results in no further entries appearing in the SG _changes feeds.

Sync Gateway should determine when this situation is non transient and take the affected DB's offline.

#Design


 Online/Offline are Idempotent operations

Ignore messages received during state transitions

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


When explicitly taking a DB offline.

New REST calls a blocked, existing processes are allowed to complete

Need to kill in progress _changes against the bucket.

Need to kill in progress _all_docs agains the bucket.



Lower Priority issue


Hard kill all open requests agains the bucket.


##Auto detect TAP feed offline

Differentiating between transient issue and permanent issue.

See other ticket.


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

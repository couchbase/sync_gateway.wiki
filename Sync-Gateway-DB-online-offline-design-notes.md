#Motivation
There are a number of use cases where Admins are currently required to restart a Sync Gateway instance. These design notes capture how Sync Gateway will be updated so that these use cases can be completed without restarting Sync Gateway.

#Use Cases
1. Admins wish to create new databases in an 'offline' state so that users can not immediately access the DB.

2. Admins want to take a DB offline on one or more Sync Gateway instances without affecting the other DB's on those instances.

3. It is possible for the TAP feed from Couchbase Server to become unavailable to a Sync Gateway instance, this results in no further entries appearing in the SG _changes feeds.

Sync Gateway should determine when this situation is non transient and take the affected DB's offline.

``
[Adam] We should make explicit the use case that originally motivated this: Make it possible to restart/reset the Sync Gateway connection to a bucket without doing a full restart of the Sync Gateway process, to address issues like dropped TAP feeds.
``

#Requirements

##Online/Offline operations must be Idempotent 

Operations called on the REST API during DB state transitions should be rejected with appropriate status code.

##Bringing a DB online

If the DB is offline because of a lost TAP feed then the DB must first be taken offline via the REST API, an appropriate status code and message will be returned.

``
[Adam] I think we only need one kind of 'offline' state for a DB - we don't need to differentiate between one that has been automatically moved offline by Sync Gateway in response to some kind of error, and one that's been administratively moved offline. However, I agree that the 'move DB online' should be rejected if the DB isn't in an offline state.
``

Config for DB instance being brought back online will be explicitly reloaded before bringing the DB online.



##Taking a DB offline.

When a DB is being taken offline the following actions must be taken

1. New REST calls on the DB are blocked and an appropriate status code returned.

2. In progress _changes feeds against the DB will be terminated and an appropriate status code returned.

``
[Adam] "continuous and longpoll _changes feeds"
``

3. In progress _all_docs calls against the DB will be terminated and an appropriate status code returned.

``
[Adam] I'm not sure this is necessary - even though _all_docs requests are served by the change cache now, I don't think they run in continuous or longpoll mode.
``

Optionally when a DB is being taken offline all open requests against the DB would be terminated and and the appropriate error codes returned to the client. The current architecture may not easily support this,implementation will depend on the estimated level of effort. 

``
[Adam] I think we agreed this wasn't needed. However, we might need to consider the case where bringing the bucket offline and then back online causes unexpected behaviour for open requests (once the actual bucket connection cycled). A way to drain existing requests would be ideal, but might not be straightforward.
``

#Operations supported while a DB is offline.
While a DB is offline the following administrative operations will still be functional.

1. Get DB config via REST API, the response will contain the “offline”:true property.

2. PUT new config parameters for DB

3. _resync: DB Should be offline when calling a resync, it is an error if DB is online when calling _resync. Taking a DB offline disconnects from it's backing store, but _resync requires a connection to underlying bucket. During _resync REST operations must remain offline.

``
[Adam] We discussed that this implies that the bucket connection remains intact when a DB is moved to the offline state - all we're really doing is setting a flag to prevent subsequent incoming requests from being served.  I think this means that the bucket disconnect/reconnect happens during the 'go online' step.  This might be at cross purposes with the "load new config when going online" mentioned above.  e.g. if you wanted to update the sync function in the config .json and run resync, you'd need to go offline, go online (loads sync function), go offline, run resync, go online.  Possible approaches: check for updated config at the start of resync (independent of 'go online'), load the updated config as part of 'go offline', instead of 'go online' (seems counter-intuitive)
``

##Auto detect TAP feed offline

Currently the SG detects when the TAP feed is not available but takes no action, Sync Gateway should differentiate between transient issues and service impacting issues with loosing the TAP feed.

Once Sync Gateway determines that the loss of the TAP feed is impacting service availability it should automatically take all affected DB's offline following the standard offline operation semantics described above.

See ticket #722.

## Creating a DB

Can pass “offline”:true to REST API for “createDB” operation so that DB is initially offline.

##Web Hooks

New Bucket level events should be added to WebHooks, these could be used to trigger changes to external systems such as load balancers.
```
[Adam] Should be handled as a separate ticket - lower priority
```
##Logging

Additional logging should be added for the online/offline operations, these should be logged at level 'WARNING' as these operations can impact service availability.


#Additional Actions

##Documentation

Update Best Practices Guide
Update Developer Portal Docs

##Tickets

Add a reload config operation to the REST API, to reload all config for the SG instance.
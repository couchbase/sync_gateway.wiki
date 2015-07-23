

#Implementation Notes

##Online/Offline operations must be Idempotent 

In database.go

Add

offline		bool

to DatabaseContext struct

A request to take a db offline/online will check the offline status, if the DB is already in the target status, take no action and return success status.

While state change is taking place write lock will be taken on DBContext

##Bringing a DB online

When a DB is going online the following actions must be taken

1. Call Close() on the current DatabaseContext

2. Reload the config for the DB instance being brought back online

3. Call NewDatabaseContext() for loaded configuration

4. Replace old DatabaseContext with new DatabaseContext

##Taking a DB offline.

When a DB is taken offline the following actions must be taken

1. Take a write lock on the DatabaseContext, set offline to true

Update routing.go

Modify WrapRouter

If a matching route is found 

check for DB in Match and check for DB offline status.

If DB is offline 

return HTTP status 

503 Service Unavailable “Service is currently under maintenance”

otherwise process request as normal

2. Pass an "Exit" message into any active changes feeds for the DB

In the changes feed select block call 

break loop

to terminate the changes feed to the client

3. (OPTIONAL) when a DB is being taken offline all open requests against the DB should be drained and the appropriate error code returned to the client. The current architecture may not easily support this, the decision to implement will depend on the estimated level of effort vs the added value to clients.

Note: there does not appear to be any easy way to achieve this, possibly if we supported Hijack on requests we might be able to Hijack any open requests and force termination.

#Operations supported while a DB is offline.
While a DB is offline the following administrative operations will still be functional.

1. /db/ REST API, the response will contain an offline property

The property value will be read from the DatabaseContext offline

“offline”:true

2. Add a new handler for PUT method on /db/_config/

Add

handlePutDbConfig

3. Run a _resync for an updated sync function

A DB Should be offline when calling _resync via the REST API, if the DB is online an error status code should be returned to the caller. 
The main steps of the _resync function are:

 1. Follow same process to bring DB online
 2. Set DatabaseContext offline to true
 4. Resync all document in the DB 

##Auto detect TAP feed offline

TBD


## Creating a DB

When creating a DB via REST API a caller can pass “offline”:true, Sync Gateway will create the DB but leave it in the offline state.

This should require no additional changes

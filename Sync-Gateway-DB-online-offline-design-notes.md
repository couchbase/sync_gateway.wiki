#Overriding Goal

Avoid SG shutdown and restart where possible.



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


Auto detect TAP feed offline

Differentiating between transient issue and permanent issue.

See other ticket.


Web Hooks

Bucket level events, can be used to trigger LB changes e.t.c.

Update logging

WARNING: level messages


Documentation

Update Best Practices Guide/ Portal Docs


Add New Ticket

Optionally add a reload config REST API, to reload all config

## Problem

Applications that need to do custom auth (eg, against an LDAP server), need to do a lot of work that could otherwise be avoided if something was provided in Sync Gateway and Couchbase Lite that did some of the heavy lifting for them.

## Proposal

* Add a new endpoint to Sync Gateway endpoint called `/{db}/_custom_auth`, which would proxy HTTP requests to a pre-configured App Server URL.
* The Sync Gateway would treat the request as a "blob" and simply pass it along to the App Server.
* The App Server would return a status code that indicate whether the custom auth attempt was successful (eg, 200 if successful, or 401 Unauthorized if failed).
* The Sync Gateway could set session cookies on the response if needed, which Couchbase Lite would automatically pick up and use in replication.
* If needed, before returning the response to an incoming proxied request from Couchbase Lite, the App Server could synchronously make a request to the Sync Gateway admin port to create a user.

_(Notes: The gateway needs to know what user ID to log in. Either that needs to be returned from the app server (as part of a JSON response body?) or it needs to be a known field of the initial user request. Probably the former is more flexible. Also, I don't think the app server should need to create a user account manually. If it signals success, but the gateway doesn't already have a user account with that ID, it can just create a new one. --Jens)_

## Hypothetical Case Study: Widgets Inc, Enterprise App

* Widgets Inc has created an iOS App which they are distributing to their sales force with their Enterprise developer certificate.
* The iOS app will only be expected to function with their organization (as opposed to being multi-tenant).
* When the user opens the app, the first thing they will be presented with is a login screen.
* They already have a Microsoft Active directory server that contains all users in their org.

## First pass: Basic Auth 

![screenshot](http://cl.ly/image/2U3R1P0Q0j0z/BasicAuthCustomAuth.png)

_(Notes: I don't think it makes sense to do basic auth this way. The gateway has to store the user's password, which can then go out of sync with the remote auth system. --Jens)_

## Second pass: Session Based Auth

They realize that they want to force users to login every 48 hours, and so they decide to enforce that on the Sync Gateway level.  Here's how the interaction looks after that change:

![screenshot](http://cl.ly/image/3E1y1T3K2J0g/SessionBasedCustomAuth.png)

## Related

It is similar to the approach outlined in [Allow people to plugin custom app server into Sync Gateway](https://github.com/couchbase/sync_gateway/issues/430) ([PR](https://github.com/couchbase/sync_gateway/pull/435))

The differences being:

* The endpoint would be named `/{db}/_custom_auth` rather than `/_appserver`.  (it would need to be per-database, since the custom auth server might have different behavior for each db)
* The endpoint would be understood to *only* be related to custom auth.
* Sync Gateway would possibly set a session cookie on the response.
* There might be a strict subset of allowed requests / responses between Couchbase Lite <-> App Server.
* Couchbase Lite would be more involved, and would expose an [Authenticator](http://developer.couchbase.com/mobile/develop/references/couchbase-lite/couchbase-lite/replication/authenticator/index.html) class which knew how to communicate with the `/_appserver` endpoint.

# Authentication & Authorization

Sync Gateway supports user accounts that are allowed to access only a subset of channels (and hence documents).

## Accounts

Accounts are managed through a parallel REST interface that runs on port 4985 (by default, but this can be customized via the `authaddr` command-line argument). This interface is privileged and for internal use only; instead, we assume you have some other server-side mechanism for users to manage accounts, which will call through to this API.

The URL for a user account is simply "/*databasename*/_user/*name*" where _name_ is the username and _databasename_ is the configured name of the database. The typical GET, PUT and DELETE methods apply. The contents of the resource are a JSON object with the properties:

* "name": The user name (same as in the URL path). Names must consist of alphanumeric ASCII characters or underscores.
* "admin_channels": Describes the channels that the user is granted access to by the administrator. Its format is a dictionary/object whose keys are channel names and values are integers. Each value represents the database sequence number at which the user got access to that channel.
* "all_channels": Like "admin_channels" but also includes channels the user is given access to by other documents via a sync function. (This is a derived property and changes to it will be ignored.)
* "roles": An optional array of strings -- the roles (q.v.) the user belongs to.
* "password": In a PUT or POST request, put the user's password here. It will not be returned by a GET.
* "disabled": Normally missing; if set to `true`, disables access for that account.
* "email": The user's email address. Optional, but Persona login (q.v.) needs it.

You can create a new user either with a PUT to its URL, or by POST to `/$DB/_user/`. (On the admin port, remember.)

A note on changing a user's `admin_channels` property: If you add channels to the dictionary, set the associated sequence number to 0. When saved it will be changed to the database's current maximum sequence. This ensures that the user's changes feed will correctly send the documents with that channel.

### Anonymous/Guest Access

There is a special user account named `GUEST` that applies to unauthenticated requests. Any request to the public API that does not have an `Authorization` header or a session cookie is treated as coming from the `GUEST` account. This account (and hence, all anonymous access) is disabled by default; to enable it you can clear its `disabled` property. You'll probably also want to give it access to some channels, else anonymous requests won't be able to access any documents:

    curl -X PUT localhost:4985/$DB/_user/GUEST --data \
        '{"disabled":false, "admin_channels":{"public":1}}'

[Note: the format of `admin_channels` is likely to change in the future, probably to a simple array like `["public"]`. If the above example doesn't work, it's likely that we changed the format but haven't updated this page yet, so try the array and complain to us!]

## Roles

A user account can be assigned to zero or more _roles_. Roles are simply named collections of channels; a user inherits the channel access of all roles it belongs to. This is very much like Unix groups, except that roles do not form a hierarchy.

Roles are accessed through the admin REST API much like users are, through URLs of the form "/_database_/_role/_name_". Role resources have a subset of the properties that users do: `name`, `admin_channels`, `all_channels`.

Roles have a separate namespace from users, so it's legal to have a user and a role with the same name.

## Authentication

### HTTP

 Sync Gateway allows clients to authenticate using either HTTP Basic Auth or cookie-based sessions. The only difference is that we've moved the session URL from `/_session` to `/dbname/_session`, because in the Sync Gateway user accounts are per-database, not global to the server.

### Persona

Sync Gateway also supports [Mozilla's Persona (aka BrowserID) protocol](https://developer.mozilla.org/en-US/docs/persona) that allows users to log in using their email addresses.

To enable it, you need to add a top-level `persona` property to your server config file. Its value should be an object with an `origin` property containing your server's canonical root URL, like so:

    {
        "persona": { "origin": "http://example.com/", "register": true },
        ...

Alternatively, you can use a `-personaOrigin` command-line flag whose value is the origin URL.

(The `origin` URL must be specified explicitly because the Persona protocol requires both client and server to agree on the server's identity, and there's no reliable way to derive the URL on the server, especially if it's behind a proxy.)

Once that's set up, you need to set the `email` property of user accounts, so that the server can look up the account based on the email address given in the Persona credentials.

Clients log in by POSTing to `/dbname/_persona`, with a JSON body containing an `assertion` property whose value is the signed assertion received from the identity provider. Just as with a `_session` login, the response will set a session cookie.

### Facebook

Sync Gateway also supports [Facebook Login](http://facebook.com) that allows users to log in using their facebook account.

To enable it, you need to add a top-level `facebook` property to your server config file. 

    {
        "facebook": { "register": true },
        ...

Clients log in by POSTing to `/dbname/_facebook`, with a JSON body containing:

* `access_token` - the access token returned from facebook
* `email` - the email address of the user
* `remote_url` - the sync gateway replication endpoint URL

Just as with a `_session` login, the response will set a session cookie.

### Account Registration

If the `register` property of the Persona or Facebook configuration is true, then clients can implicitly register new user accounts by authenticating through Persona or Facebook. If the gateway verifies the client's assertion, but no existing user account has that email address, it will create a new user account for that email and return a session cookie.

The new account's username will be the same as the authenticated email address, and it will have a random password. There is no way to retrieve the password, so in the future the client must continue to log in using Persona or Facebook, unless the app server replaces the password with one known to the client.

### Custom (Indirect) Authentication

An app server can also create a session for a user by POSTing to `/dbname/_session` on the [[Admin REST API]]. This allows the app server to optionally do its own authentication, using the following control flow:

1. Client sends credentials to your app server.
2. App server's handler authenticates the credentials however it wants (LDAP, OAuth, ...)
3. App server POSTs username to gateway admin's `/dbname/_session` enpoint.
4. If this fails with a 401 status, there is no gateway user account with that name; the app server can create one (also using the admin API) and then repeat the `_session` request.
4. Finally the app server adds a `Set-Cookie:` HTTP header to its response to the client, using the session cookie name and value received from the gateway.

Subsequent client requests to the gateway will now include the session in a cookie, which the gateway will recognize. (This assumes that your site is configured so that your app's API and the gateway appear on the same public hostname and port.)

### Session Expiration

By default, a session created on the Sync Gateway will last 24 hours.

If you are creating sessions via sending a POST request to `/db/_session` you can set a custom value which will override the system default.

However if you are using Persona for authentication, currently the only way to customize this is by modifying the `kDefaultSessionTTL` const in `rest_session.go`.  If you would like this to be customizable via the configuration json, please create an issue.

**NEXT: [[Troubleshooting]]**
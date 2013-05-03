# Admin REST API

The admin port runs on :4985, where you create and inspect users and roles. It also has APIs for listing users and roles.

It also has everything that's available on the standard :4984 port but without read-restrictions.

## Don't Open :4985 Publicly

This port belongs behind your firewall.

For now [the source code is the best place to look for URL layout](https://github.com/couchbaselabs/sync_gateway/blob/master/rest/authrest.go#L188)
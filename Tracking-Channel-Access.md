The Gateway needs to be able to track when users gain and lose access to channels, primarily when it generates the `_changes` feed:

* When a user is given access to a channel, the feed needs to add all documents in that channel, even those with sequence numbers predating the feed's `since` parameter.
* When a user loses access to a channel, a continuous or long-poll feed needs to ignore all further changes to documents that belong only to that channel.

It may also be useful to expose a separate channel-access feed that the client can use to quickly catch up on what it's gained or lost access to.

Currently we only compute the user's current access, not any history of it. So we know that user U has access to channel C and not channel D, but not _when_ (in terms of sequences) C was added, and not whether D used to be available (and if so when it was removed.)

So there are two things we need to do: first, track at what sequence number a document grants or revokes access to a channel; and second, query that in a way that lets use easily create a per-user list of when channels were added and removed.

## Document

The Gateway metadata (`_sync` field) of a document includes a field called `access` whose value is a map from user (or role) names to lists of channels. For example:

    {
        "_sync": {
            "access": {
                "alice": ["ABC", "CBS", "MTV"],
                "bob": ["Cinemax"],

This is generated directly from the `access()` calls made from the app-defined `sync()` function.

This field's _raison d'être_ is to be used as input for the `access` view's map function, which emits the user/channel-list pairs:

    "alice" --> ["ABC", "CBS", "MTV"]
    "bob" --> ["Cinemax"]

...which are then queried when rebuilding a user's set of available channels.


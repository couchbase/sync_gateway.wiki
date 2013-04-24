**Problem:** The Gateway needs to be able to track when users gain and lose access to channels, primarily when it generates the `_changes` feed:

* When a user is given access to a channel, the feed needs to add all documents in that channel, even those with sequence numbers predating the feed's `since` parameter.
* When a user loses access to a channel, a continuous or long-poll feed needs to ignore all further changes to documents that belong only to that channel.

It may also be useful to expose a separate channel-access feed that the client can use to quickly catch up on what it's gained or lost access to.

Currently we only compute the user's current access, not any history of it. So we know that user U has access to channel C and not channel D, but not _when_ (in terms of sequences) C was added, and not whether D used to be available (and if so when it was removed.)

So there are two things we need to do: first, track at what sequence number a document grants or revokes access to a channel; and second, query that in a way that lets use easily create a per-user list of when channels were added and removed.

## Document

### The Story So Far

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

### What To Do

We need to attach a sequence number to every {username, channel} pair. When updating the document's `access` field, compare it against the previous value of the field. Any changed pairs should be given the current sequence number. What we'd have then is like

                "alice": {"ABC": 17, "CBS": 233, "MTV": 96],
                "bob": {"Cinemax": 208, "CBS": -234},

The extra {bob, CBS} pair indicates (by its negative sequence) that Bob _lost_ access to CBS at sequence 234.

This will then get emitted into the `access` view as

    ["alice", "ABC"] --> 17
    ["alice", "CBS"] --> 233
    ["alice", "MTV"] --> 96
    ["bob", "Cinemax"] --> 208
    ["bob", "CBS"] --> -234

We can now add a reduce function that returns the minimum value, and query the view with a group level of 2. This will return a list of unique [user, channel] keys, the value of each of which is the sequence number at which the user got (or lost) access to the channel.

(The reduce isn't actually quite as simple as a normal `min()` function. It actually has to treat negative numbers as larger than positive numbers, so that access removals have lower priority.)
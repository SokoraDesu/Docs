# `/moderation ban`

> Bans a user.

!!!note This is built from source
    This reference is built directly from our source code, so it’s always up to date. Do note that the format is a bit messy, we’re still working on improving it.


## Arguments

**user**. (USER): The user that you want to ban. (you can provide a user ID)

**reason**? (TEXT): The reason for the ban.

**duration**? (TEXT): The duration of the ban (e.g 2mo, 1y).

**del**? (TEXT): Time of messages to delete (e.g 6h, 30m, max - 7d).

**silent**? (BOOL): If true, the user won’t be notified about this action (overrides the server setting).
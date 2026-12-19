# `/moderation lock`

> Locks a channel.

!!!note This is built from source
    This reference is built directly from our source code, so it’s always up to date. Do note that the format is a bit messy, we’re still working on improving it.


## Arguments

**reason**? (TEXT): The reason for locking the channnel.

**channel**? (CHANNEL): The channel that you want to lock.

**silent**? (BOOL): If true, the message saying you locked the channel won’t be sent (overrides the server setting).
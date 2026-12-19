# `/moderation slowdown`

> Slows a channel down.

!!!note This is built from source
    This reference is built directly from our source code, so it’s always up to date. Do note that the format is a bit messy, we’re still working on improving it.


## Arguments

**time**. (TEXT): Time to slow the channel down to (e.g 30m, 2h, max - 6h). 0 for no slowdown.

**reason**? (TEXT): The reason for the slowdown.

**channel**? (CHANNEL): The channel that you want to slowdown.

**silent**? (BOOL): If true, the message saying you slowed the channel won’t be sent (overrides the server setting).
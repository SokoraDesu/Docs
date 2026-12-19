# `/ping`

> Shows the current ping and uptime of Sokora.

!!!note This is built from source
    This reference is built directly from our source code, so it’s always up to date. Do note that the format is a bit messy, we’re still working on improving it.


**Only runs in Guild context**

A simple command that shows ping, i.e. the latency between you and the bot. If it’s very high it means either Discord servers or our own servers are having a bad time, which is an explanation if you start having bot errors.
Normal values are around 400 to 500 milliseconds for latency and 100 to 300 milliseconds for heartbeat.
You can also see uptime, if it’s very low (e.g. just a few hours or days) it means the bot restarted recently, which means either a new update or a sudden failure (which could also explain issues).
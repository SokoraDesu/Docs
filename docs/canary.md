---
hide:
  - navigation
---

# Have an early look at what’s next, with Sokora Canary

Sokora Canary is a separate Discord bot we use for canary testing. This means Sokora Canary pulls untested updates whenever our development team pushes new code, which lets you test new features way earlier than the rest!

## How does that even work?

It’s quite simple, actually.

Sokora, like all software in the world, is made out of ([publicly available](https://github.com/SokoraDesu/Sokora)) source code. Making a change to said code doesn’t immediately result in a Sokora update, as we obviously don’t implement all changes at once, development of a new version is a long process. So changes done relatively fast get stacked up until we make a release (which implies a bunch of other processes like testing, changelog updates, etc.) that slow things down in the name of quality.

Sokora Canary skips this chain; its a separate bot that is updated immediately when we change our source code.

This means you get to test new code immediately, at the expense of finding bugs often.

### Update announcements

Sokora Canary announces its own updates whenever we add code to `dev`. These announcements are sent as messages to your moderation channel and look like this:

![Screenshot of a Canary update message](./canary-ss.png)

Canary directly takes the developer commit history (a developer-only list of changes, not really meant for the public), which is why the format looks strange at first, but it’s not hard to read.

Each block of text has a bunch of green lines explaining what was changed (each update has one or more sets of changes, or “commits”), and below the author’s username is listed (their [GitHub](https://github.com/SokoraDesu/Sokora/graphs/contributors?all=1) username, not the Discord one) together with a commit hash (which you can use in Sokora’s code repository to find the individual commit).

To keep the message short, if there’s many commits in a single update you’ll be given a link to view the full update in your browser.

## Why would I use this?

There are many reasons you’d want to use Sokora Canary

!!!warning "Where to use it"
    Obviously, you’ll want to use it in a server that doesn’t matter much, as database and settings for Sokora Canary have **no guarantee of data persistance**, it might dissapear from one update to another. Privacy of data does remain guaranteed though.

### Help make the bot better!

Sokora Canary users get to test the bot early and find issues early: if you report to us the bugs you find, you’re doing us a great favor! You make the bot better for yourself and for the rest.

### Have a say in how we shape the bot!

You don’t only get to see what’s broken, you also see what’s working but not released yet. Suggestions made by Canary users have priority, and while we obviously don’t guarantee anything, your feedback will always be taken into account.

### Badges!

Canary users who successfully report issues or get suggestions accepted will be credited in the next stable release’s changelog. Getting this several times will get you a badge that shows up in `/user`, `/leaderboard` and the `/serverboard` page of servers you own. More rewards for particularly helpful Canary testers are being thought of, suggestions are welcome.

---

For all three cases, you can report issues or make suggestions here:

- In our Discord server (there’s a forum channel for that)
- In our GitHub repository (log in, then use the “Issues” tab)
- For errors, Sokora should show you a “Report” button; it triggers a modal you can use to report the issue in place

## Sounds cool! Invite link?

[Add Sokora Canary clicking here](https://discord.com/oauth2/authorize?client_id=1304482000631234662). Thank you, and happy testing!

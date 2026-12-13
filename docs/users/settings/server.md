!!!note This is built from source
    This reference is built directly from our source code, so it’s always up to date. Do note that the format is a bit messy, we’re still working on improving it.

## leveling
> Customize the behavior of the leveling system.
### <span style="font-weight: 300">leveling.</span>enabled
✅ • `BOOL` type • defaults to **true**:

Enable/disable the leveling system.
### <span style="font-weight: 300">leveling.</span>channel
📝 • `CHANNEL` type • no default:

Channel for logging leveling-related stuff (e.g., someone leveling up).
### <span style="font-weight: 300">leveling.</span>block_channels
🚫 • `CHANNEL` type • no default:

Channels where messages aren’t counted.
### <span style="font-weight: 300">leveling.</span>xp_gain
📈 • `INTEGER` type • defaults to **2**:

Set the amount of XP a user gains per message.
### <span style="font-weight: 300">leveling.</span>global_multiplier
🗺️ • `INTEGER` type • defaults to **1**:

Multiplies the XP gained per message (e.g 1.5x will make 2xp 3).
### <span style="font-weight: 300">leveling.</span>cooldown
⏱️ • `INTEGER` type • defaults to **2**:

Set the cooldown between messages that add XP (in seconds).
### <span style="font-weight: 300">leveling.</span>difficulty
🧩 • `INTEGER` type • defaults to **1**:

Set the difficulty (e.g., 2 will make it 2x harder to level up).
### <span style="font-weight: 300">leveling.</span>rewards
🌟 • `OBJECT` type • no default:

Set roles and channels to be granted to users who reach specific levels.
### <span style="font-weight: 300">leveling.</span>multipliers
🧮 • `OBJECT` type • no default:

Set multipliers to roles and channels.
## moderation
> Change Sokora’s settings related to moderation.
### <span style="font-weight: 300">moderation.</span>events
📅 • `SELECT` type • no default:

Select what events you want to see in your log channel.
### <span style="font-weight: 300">moderation.</span>channel
📋 • `CHANNEL` type • no default:

Channel for logging moderation events.
### <span style="font-weight: 300">moderation.</span>silent
🔇 • `BOOL` type • no default:

If enabled, all moderation actions will be done without pinging the affected user.
## news
> Configure news for your server.
### <span style="font-weight: 300">news.</span>channel
📰 • `CHANNEL` type • no default:

Channel where news posts are sent.
### <span style="font-weight: 300">news.</span>role
📢 • `ROLE` type • no default:

Roles that should be pinged when a news message is sent.
### <span style="font-weight: 300">news.</span>edit_original_message
✏️ • `BOOL` type • defaults to **true**:

Whether or not the original message should be edited when a news message is updated.
### <span style="font-weight: 300">news.</span>categories
🗃️ • `OBJECT` type • no default:

Configure news categories that ping certain roles and post in different channels.
## starboard
> Configure the starboard system.
### <span style="font-weight: 300">starboard.</span>enabled
✅ • `BOOL` type • no default:

Enable/disable the starboard.
### <span style="font-weight: 300">starboard.</span>channel
📌 • `CHANNEL` type • no default:

Channel where starred messages appear.
### <span style="font-weight: 300">starboard.</span>emoji
⭐ • `TEXT` type • defaults to **⭐**:

Emoji used for starring messages.
### <span style="font-weight: 300">starboard.</span>threshold
🦾 • `INTEGER` type • defaults to **3**:

Reactions needed for a message to be starred.
## serverboard
> Configure your server’s appearance on the serverboard.
### <span style="font-weight: 300">serverboard.</span>shown
🌐 • `BOOL` type • no default:

Whether or not the server should be shown on the serverboard.
### <span style="font-weight: 300">serverboard.</span>server_invite
🔗 • `BOOL` type • no default:

Whether to show a server invite link on the serverboard page.
### <span style="font-weight: 300">serverboard.</span>invite_channel
📨 • `CHANNEL` type • no default:

Channel for the invite. If not set, uses the first channel in the channel list.
## welcome
> Change how Sokora welcomes your new users.
### <span style="font-weight: 300">welcome.</span>join_channel
📥 • `CHANNEL` type • no default:

Channel where welcome messages are sent.
### <span style="font-weight: 300">welcome.</span>join_text
👋 • `TEXT` type • defaults to **Welcome to (servername), (name)! Interestingly, you just helped us reach (count) members. Have a nice day!**:

Text sent when a user joins. Use (variables) to add dynamic info, run /help variables for info.
### <span style="font-weight: 300">welcome.</span>leave_channel
📤 • `CHANNEL` type • no default:

Channel where leave messages are sent.
### <span style="font-weight: 300">welcome.</span>leave_text
🚪 • `TEXT` type • defaults to **(name) has left the server! 😥**:

Text sent when a user leaves. Use (variables) to add dynamic info, run /help variables for info.
### <span style="font-weight: 300">welcome.</span>join_dm
💌 • `BOOL` type • no default:

Whether or not the bot should send a custom DM message to the user upon joining.
### <span style="font-weight: 300">welcome.</span>dm_text
📬 • `TEXT` type • defaults to **Welcome to (servername), (name)! Interestingly, you just helped us reach (count) members. Have a nice day!**:

Text sent in the user’s DM when they join the server. Use (variables) to add dynamic info, run /help variables for info.
### <span style="font-weight: 300">welcome.</span>roles
🎭 • `ROLE` type • no default:

The roles that should be given to the user when they join.
## easter
> Enable/disable easter eggs.
### <span style="font-weight: 300">easter.</span>enabled
✅ • `BOOL` type • no default:

Whether or not the bot should reply to certain messages with "easter egg" messages.
### <span style="font-weight: 300">easter.</span>enabled_eggs
🐣 • `SELECT` type • no default:

Specific easter eggs to enable. If none are selected, all easter eggs are enabled.
### <span style="font-weight: 300">easter.</span>allowed_channels
💬 • `CHANNEL` type • no default:

Channels where easter eggs are allowed. If empty, eggs are allowed in all channels.
### <span style="font-weight: 300">easter.</span>chances
⭕ • `INTEGER` type • defaults to **3**:

From 1 to 10, how likely should it be for easter eggs to trigger. Both 0 and 10 enable them always.
## interkora
> Enable/disable the Interkora system. (Work in progress, use only for testing).
### <span style="font-weight: 300">interkora.</span>enabled
✅ • `BOOL` type • no default:

Enable/disable Interkora, **an experiment not expected yet to work properly.**
### <span style="font-weight: 300">interkora.</span>whitelist
📑 • `USER` type • no default:

List of users/bots authorized to use Interkora. Owners and users with Administrator are always allowed.
### <span style="font-weight: 300">interkora.</span>webhook_whitelist
📑 • `TEXT` type • no default:

List of webhook IDs authorized to use Interkora.
## notifications
> Change how Sokora warns you about server issues
### <span style="font-weight: 300">notifications.</span>channel
📤 • `CHANNEL` type • no default:

Channel where notifications messages are sent.
### <span style="font-weight: 300">notifications.</span>dm_owner
📨 • `BOOL` type • no default:

Whether or not should the bot DM the server owner with this server’s notifications.

# Commands And Features

## Moderation
### Ban
This command has 3 variations:
* Normal - Bans the member from the server and deletes the user's messages from the last 7 days. -  `ban <member> {reason}`
* Save - Bans the member from the server without deleting the user's messages. - `ban save <member> {reason}`
* Force - Bans a user from the server even if the user's isn't in the server - `ban force <userID> {reason}`

***
### Softban
Bans a user, deletes the user's messages and immediately unbans - `softban <member> {reason}`

***
### Unban
Unbans a banned user from the server - `unban <userID> {reason}`

***
### Kick
Kicks a member from the server - `kick <member> {reason}`
***
### Mute
Mutes a member from talking - `mute <member> {reason}`
***
### Temporary mute (This command may be merged into the normal mute command in the next update)
Temporarily mutes a member from talking - `tempmute <member> {user}` - The bot then prompts you to give a reason for the mute
***
### Purge
Deletes the given number of messages in the channel - `purge <number>`
***
### Nickname
Changes the nickname of a member - `nick <member> {new nickname}`
***
### Slowmode
Changes the slowmode of a channel - `slowmode <duration>` - Duration must be in seconds
***
# Automoderation
## Anti Advertising
The bot instantly deletes any messages containing invite links that is not of the current server.
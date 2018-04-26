## Discord IDs
### Channel and guild identifiers
1. Go to [Discord web site](https://discordapp.com/) and login into your group
2. Enter required channel
3. Look at the UEL in your browser. For example: https://discordapp.com/channels/415097131124160779/415097964180847113
where
  * 415097131124160779 - your guild ID
  * 415097964180847113 - your current channel ID

## CCP IDs
### Developer Application
1. Go to [CCP website](https://developers.eveonline.com/applications)
2. Login with your account
3. Add new application
  * Select **Authentication & API Access** connection type
  * Select **esi-characters.read_chat_channels.v1: Allows reading a character's chat channels** and 
**esi-characters.read_notifications.v1: Allows reading a character's pending contact notifications** permissions
  * Enter callback url identical to the one in settings.json file
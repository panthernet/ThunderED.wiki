## Introduction

This guide also covers one important thing: how to correctly bind your Discord, CCP app and Bot together.
In short:
 * Create Discord group and remember its GuildID (will be put into settings.json)
 * Create Discord bot on their web site, add it to your Discord group. Remember TOKEN (will be put into settings.json)
 * Create CCP app on their web site and remember **Client ID** and **Secret Key** (will be put into settings.json)

Read below for the detailed explanation.

## Discord IDs
### Channel and guild identifiers
1. Go to [Discord web site](https://discordapp.com/) and login into your group (or create new one)
2. Enter required channel
3. Look at the URL in your browser. For example: https://discordapp.com/channels/415097131124160779/415097964180847113

where
  * 415097131124160779 - your guild ID (will be put into settings.json)
  * 415097964180847113 - your current channel ID

Switch between your channels to get their IDs from URL.

### Bot ID
1. Go to [settings](https://discordapp.com/developers/applications/me/create) and create new bot
2. Remember **TOKEN** value on a BOT page in the menu (will be put into settings.json)

![](http://joxi.ru/p27W3GMhK0vYj2.jpg)
3. Get Cient ID

![](http://joxi.ru/12MWN8Ghl4nQWr.jpg)
4. Add Discord bot to you group using this link: https://discordapp.com/oauth2/authorize?&client_id=YOUR_BOT_CLIENT_ID&scope=bot&permissions=0 . Replace **YOUR_BOT_CLIENT_ID** by your Discord app client ID.

5. **IMPORTANT!** Assign Discord role to the bot inside your group with the privileges to change roles, names, etc. (preferably Admin). Make sure this role is **on top** of the common member roles in the Discord group role settings window. The order of roles in the Discord settings window **is important**! Roles can't mess with the roles which are on top of them.


## CCP IDs
### Developer Application
1. Go to [CCP website](https://developers.eveonline.com/applications)
2. Login with your account
3. Add new application
  * Select **Authentication & API Access** connection type
  * Select following permissions:
    * **esi-characters.read_chat_channels.v1: Allows reading a character's chat channels**
    * **esi-characters.read_notifications.v1: Allows reading a character's pending contact notifications**
    * **esi-universe.read_structures.v1: Allows querying the location and type of structures that the character has docking access at**
    * **esi-mail.send_mail.v1**: Allows send e-mail on behalf of the character
    * **esi-mail.read_mail.v1**: Allows read character e-mail
  * Enter callback url identical to the external IP and Port in settings.json file like: http://127.0.0.1:3000/callback.php . Don't forget to strictly specify **callback.php** file endpoint. You can do it later when you setup your bot instance and find out what external address/port you will use.
4. Remember **Client ID** and **Secret Key** from apps main page (will be put into settings.json)

## EVE IDs
### Character, System, Region, Corporation or Alliance ID
1. Goto [Zkillboard.com](http://www.zkillboard.com)
2. Find required character, corp, alliance, region or system and look at the browser URL. For example: https://zkillboard.com/alliance/99004333/
where 99004333 is your ID

Go to [Configure settings.json](https://github.com/panthernet/ThunderED/wiki/Configure-settings.json)
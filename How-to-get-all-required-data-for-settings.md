## Discord IDs
### Bot ID
1. Go to [settings](https://discordapp.com/developers/applications/me/create) and create new bot
2. Get Cient ID

![](https://user-images.githubusercontent.com/4639349/33805840-d2b112a0-ddb6-11e7-8311-e1ed1af0b388.PNG)
3. Add Discord bot to you group using this link: https://discordapp.com/oauth2/authorize?&client_id=YOUR_BOT_CLIENT_ID&scope=bot&permissions=0 . Replace **YOUR_BOT_CLIENT_ID ** by your Discord app client ID.

4. **IMPORTANT!** Assign bot Discord role with the privileges to change roles, names, etc. (preferably Admin). Make sure this role is **on top** of the common member roles in the Discord group rle settings window. 

### Channel and guild identifiers
1. Go to [Discord web site](https://discordapp.com/) and login into your group
2. Enter required channel
3. Look at the URL in your browser. For example: https://discordapp.com/channels/415097131124160779/415097964180847113

where
  * 415097131124160779 - your guild ID
  * 415097964180847113 - your current channel ID

Switch between your channels to get their IDs from URL.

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
  * Enter callback url identical to the external IP and Port in settings.json file like: http://127.0.0.1:3000/callback.php . Don't forget to strictly specify **callback.php** file endpoint.
4. Copy **Client ID** and **Secret Key** from apps main page

## EVE IDs
### Character, System, Region, Corporation or Alliance ID
1. Goto [Zkillboard.com](http://www.zkillboard.com)
2. Find required character, corp, alliance, region or system and look at the browser URL. For example: https://zkillboard.com/alliance/99004333/
where 99004333 is your ID

Go to [Configure settings.json](https://github.com/panthernet/ThunderED/wiki/Configure-settings.json)
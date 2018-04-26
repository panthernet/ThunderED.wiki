Okay the most difficult part of the setup is correct settings configuration. Here is the breakdown of all the settings with the REQUIRED mark meaning the setting must be filled with correct value before you start the bot.

### "config" section

* **botDiscordToken** - (REQUIRED) Discord bot token value
* **botDiscordName** - (REQUIRED) the name of the bot to display in Discord
* **botDiscordGame** - this string will be displayed in Discord under the bots name
* **botDiscordCommandPrefix** - (REQUIRED) single symbol which will represent bot command
* **discordGuildId** - (REQUIRED) ID of your Discord group (guild)
* **discordAdminRoles** - (REQUIRED) at least one role name from Discord with admin privilegies
* **discordGeneralChannel** - (REQUIRED) ID of the general Discord channel in your group
* **comForbiddenChannels** - the list of numeric channel IDs in which bot commands will be ignored
* **language** - interface and message language. Supported values: "ru-ru" and "en-us". Note that console text and logs will always be in english.
* **useEnglishESIOnly** - sprecifies if queries and results from ESI should be received only in english or using the **language** settings.
* moduleCharCorp - enable char and corp query module (!char and !corp commands)
* moduleAuthCheck - enable auth check module which checks all authenticated users and strips roles if user has left your corp or alliance.
* moduleAuthWeb - enable web authentication module which allows specified corp or alle members to join your Discord group
* moduleKillFeed - enable kills feed module
* modulePriceCheck - enable price check module (!pc, !jita etc. commands)
* moduleTime - enable eve time module (!time command)
* moduleFleetup - (NOT IMPLEMENTED) enable fleetUp module
* moduleJabber - enable jabber integration module
* moduleMOTD - (NOT IMPLEMENTED) enable channel MOTD module
* moduleNotificationFeed - enable notifications feed module
* timeFormat - preferred time format
* welcomeMessage - display welcome message with authentication offer to all new users joining your Discord group hallway
* cachePurgeInterval - time interval in minutes to purge all outdated cache
* memoryUsageLimitMb - memory usage limit in Mb. If app reaches that limit it will try to free some memory.
* logSeverity - log all the app messages by specified severity and above (Values: Info, Error, Critical)
* logNewNotifications - FALSE by default. Set to TRUE if you want to log all raw notifications data the bot will fetch. This is needed to catch notifications which the bot could not yet process. Send me acquired data to add notifications you will like to be processed by the bot.

### "killFeed" section
* bigKill - numeric value in ISK to consider the kill to be BIG enough
* bigKillChannel - numeric channel ID to post all GLOBAL big kills in EVE, 0 to skip
* losses - process losses
* reDisqID - text value of the custom ZKillboard queue name for KM fetch
* radius - set to some value in jumps for radius kill report to activate
* radiusChannel - radius KM channel ID
* radiusSystem - radius central system name
* groupsConfig
**  1
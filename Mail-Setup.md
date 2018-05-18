Mail feed utilize the ESI API which require user responsible for feeding to authenticate in a special manner at least once before being able to supply mail. In order to setup this feed please follow the guide.

1. Setup **mailModule** section in **settings.json** file and add at least one group to **authGroups** section.
2. Enable at least these modules in **config** section: 
* "moduleWebServer": true
* "moduleMail": true
2. Goto web server main page (**!web** Discord command) and press **Mail Auth** button
3. Auth on the CCP web site under the authorized character.
4. That's all. At this point the bot will get ESI refresh token it will use to fetch mail.

Note: If feeder wants to stop feeding mail he should remove the bot access rights from EVE account settings [here](https://community.eveonline.com/support/third-party-applications).
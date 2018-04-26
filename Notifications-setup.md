Notifications utilize the ESI API which require all users to authenticate in a special manner at least once before being able to supply notifications data. In order to setup notifications feed please follow this guide.

1. Fill **notifications.keys** section of the **settings.json** file with the character IDs that will be authorized to feed notifications.
2. Get the special notification auth url according to your personal bot settings. Just type **getnurl** command in the bot app console to display URL in the console. It will also be written into the **logs/getnurl.txt** file
3. Send notification auth url to the people so they can pass an additional auth process.
4. That's all. At this point bot will get ESI refresh token it will use to fetch notifications. 

Note: If feeder wants to stop feeding notifications he should remove an app access rights from your EVE account settings [here](https://community.eveonline.com/support/third-party-applications).
## Linux
Make sure you've set up static `Data` folder correctly as mentioned in [Installation Guide](https://github.com/panthernet/ThunderED/wiki/Build-&-Installation). This way you ensure that all sensitive data is untouched between software updates.

### Linux OS update steps
1. Backup `edb.db` database file if you use SQLite DB (default). Also keep in mind that you have backups available in `Backups` folder.
2. Update source code. You have several options here.
    1. Download source code from Git if you use Docker: `git pull https://github.com/panthernet/ThunderED`
    2. Download [Latest Release](https://github.com/panthernet/ThunderED/releases) if you use Releases and unpack in the bot folder
    3. Use docker hub image
4. Update `settings.json` in `Data` directory. Read [Latest Release Notes](https://github.com/panthernet/ThunderED/blob/master/version.txt) for changes and look for new parameters.
5. Build from source code if you use Docker: `docker build -t thundered .` or skip this step if you use Releases.
6. Run the bot.

## Windows

### Windows OS update steps
1. Backup `edb.db` database file if you use SQLite DB (default).
2. Download [Latest Release](https://github.com/panthernet/ThunderED/releases) and unpack in the bot folder
3. Update `settings.json`. Read [Latest Release Notes](https://github.com/panthernet/ThunderED/blob/master/version.txt) for changes and look for new parameters.
4. Run the bot.


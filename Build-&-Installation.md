### Updated according to bot version 2.0.0
## **WARNING: `master` repo still contain v1! Current location of the v2.0 is the `dev` branch and docker images are located in `panthernet\THDWebServer`**. Make changes to commands in FAQ accordingly.

You can get precompiled ThunderED versions from:
1. [App release on GitHub](https://github.com/panthernet/ThunderED/releases)
2. [Docker image](https://hub.docker.com/r/panthernet/thdwebserver)
You can also manually compile [.NET core source code](https://github.com/panthernet/ThunderED) for different platforms.

**Tip:** we have **config editor** to help with the setup available from GitHub releases. Go to [How to get all required data for settings](https://github.com/panthernet/ThunderED/wiki/How-to-get-all-required-data-for-settings) page to find out what settings you have to set.

### Preparations
* Create Discord bot and CCP app. ([Look here for a guide.](https://github.com/panthernet/ThunderED/wiki/How-to-get-all-required-data-for-settings))
* Setup MySQL database (or skip it and use default SQLite out of the box)
  * Install and access MySQL server
  * Deploy **mysql.dump** provided with release or within source code root folder
  * Make sure that MySQL is allowed to receive external connections
  * Don't forget to setup **Database** config file section later

### Windows Installation Process
1. Obtain latest software release using the links above
2. (Optional) Obtain static IP or domain name for your server or web authentication will not work. CCP app requires callback address which is your machine/server address. It should be possible to access you machine from the internet to send auth data. This can require some port forwarding setup on the router or hosting.
3. Create and setup **settings.json** config file based on the **settings.def.json** file included in the package. You can use **config editor** for this (mentioned above). [Read description of different config parameters](https://github.com/panthernet/ThunderED/wiki/Configure-settings.json)
4. Run THDWebServer.exe

### Linux or Docker Installation Process
1. Install Docker for Linux. It will pull .NET Core from the image.
   * Install Docker: `sh <(curl -fsSL get.docker.com)`
   * Download docker-compose: `sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose`
   * Make docker-compose executable: `chmod +x /usr/local/bin/docker-compose`
2. Build from source code or install pre-compiled version
  * 2A. Get source code and prepare the package using the following commands as an example:
    * Download source code from Git: `git clone https://github.com/panthernet/ThunderED`
    * Go to your bot folder: `cd ThunderED/ThunderED`
    * Create settingsfile from default `cp settings.def.json settings.json` and edit it to your needs (or use Windows config editor and copy result file into Linux). [Read description of different config parameters](https://github.com/panthernet/ThunderED/wiki/Configure-settings.json)
    * Go one folder up `cd ..`
    * Build from source code: `docker build -t thundered .`
    * Your docker container name will be: `thundered:latest`
  * 2B. Pull latest pre-compiled version. You can also specify release version to grab exact release `docker pull panthernet/thundered:1.4.1`
    * Run `docker pull panthernet/thundered`
    * Your docker container name will be: `panthernet/thundered:latest`
3. Static data directory `/opt/thdwebserver` will be created automatically (or create it manually for older versions). Copy **settings.json** into newly created data directory. Static directory will be used to store sensitive data which might need to persist between updates or easily accessed by bot admin. This data includes: **settings.json**, **edb.db**, **_simplifiedAuth.txt**, **shipdata.json**, **custom_language.json**, **Templates/Messages/\*.\*** and **Logs** directory. Database file named `edb.db` will be created in this folder automatically if you use SQLite database (default). 
4. Run bot in the mode you like:
   * In the background: 
     * For 2A: `docker run -d -p 8000:8000 -v /opt/thdwebserver:/app/ThunderED/Data CONTAINER_NAME`
     * For 2B: `docker run -d -p 8000:8000 -v /opt/thdwebserver:/app/Data CONTAINER_NAME`
   * Debug: 
     * For 2A: `docker run -p 8000:8000 -v /opt/thdwebserver:/app/ThunderED/Data CONTAINER_NAME`
     * For 2B: `docker run -p 8000:8000 -v /opt/thdwebserver:/app/Data CONTAINER_NAME`
   * CONTAINER_NAME - name of the container from either 2A. or 2B. section

**WARNING: If you use Digital Ocean hosting please use search on #general channel on our Discord to solve possible IP/Port issues. In short: with DO you should add firewall rule to accept port 8000 as all ports there are closed by default.**

**Note**: Logs directory will also be located in static data directory (e.g. /opt/thdwebserver)
There is nothing really difficult with ThunderED build & installation as long as you know some programming basics. You can compile .NET core source code to self-sufficient distributive for many different platforms. NO additional software dependencies are required.

### Sample Process
1. Obtain source code (for precompiled distrib skip to 3.). If you want to build solution for target platform other than win10-x64 [please read this topic](https://blogs.msdn.microsoft.com/luisdem/2017/03/19/net-core-1-1-how-to-publish-a-self-contained-application/).
2. Publish solution (win10-x64/Release by default)
3. Copy results to your server
4. Create Discord and CCP apps. ([Look here for a guide.](https://github.com/panthernet/ThunderED/wiki/How-to-get-all-required-data-for-settings))
5. (Optional) Obtain static IP or domain name for your server or web authentication will not work as CCP app requires static callback address to send auth data.
6. Configure **settings.json** file
7. Run ThunderED.exe


Go to [How to get all required data for settings](https://github.com/panthernet/ThunderED/wiki/How-to-get-all-required-data-for-settings)
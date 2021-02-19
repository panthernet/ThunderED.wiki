**Updated for ThunderED v2.0.0**

All resources which areavailable to the web shell are located in a single root folder `wwwroot`. There are two key folders inside:
1. Assets - contains default resources
2. CustomAssets - folder for the custom resources

You can place files into the `CustomAssets` folder using the names of resources from `Assets` folder. Web shell will utilize resources from `CustomAssets` if they are available or use default ones.
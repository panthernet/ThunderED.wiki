**NOTE**: Sample config sections for all modes are available in the default settings file. Also keep in mind that we have **CONFIG EDITOR** tool to help with the configuration tuning. Get it with the latest release.

Web authentication module support different modes:

* MODE1: General auth with no special permissions
* MODE2: General auth with special ESI permissions request from applicant. Creates separate auth button on web server.
* MODE3: Preliminary auth with special ESI permissions request from applicant. Creates separate auth button on web server.
* MODE4: General or preliminary auth using character Standings system.
* MODE5: Guest mode

### MODE1 - General Auth

In this mode no additional permissions are requested from applicants. It is simple and straightforward: applicant will be successfully authenticated if his corp or alliance is specified in **AllowedCorporations** or **AllowedAlliances** params.

### MODE2 - General Auth with ESI permissions

Same as MODE1 with one notable change. Applicants will receive request during auth process to share ESI permissions specified in **ESICustomAuthRoles** param. Upon successful authentication bot will receive refresh token which will be used to get valid user access tokens from CCP to be able to query data limited by specified ESI permissions. Refresh tokens are stored in a database and can be invalidated by user at any time in EVE Online account settings on CCP web site.
**NOTE: You have to add all required ESI permissions to your CCP app before you can use them in auth process**

### MODE3 - Preliminary Auth

This mode is enabled when you set **PreliminaryAuthMode** param to True for the selected auth group. When this mode is activated it is possible for **any** applicant to pass initial auth. During this auth bot will get their ESI permissions and token as described in MODE2. Full authentication will occur automatically when user corp or alliance will match the ones specified in **AllowedCorporations** or **AllowedAlliances** params. Overwise this mode will force applicants to wait for an approval or invitation making it possible to inspect them using "JackKnife" utility named HRM before they're allowed into your corporation or alliance.

### MODE4 - Standings Auth
**WARNING**: It is strongly advised to use MODE4 standalone without any other modes active to avoid possible auth conflicts. It is also recommended to have only one feeder to avoid confusion with possible standings conflicts though the bot will just check for the first condition matching its search criteria.

This mode uses different access check system based on EVE standings. It is enabled when you specify **StandingsAuth** param block which is **null** by default. Once set it will ignore **AllowedCorporations** or **AllowedAlliances** params and will search for standings information supplied by characters specified in **CharacterIDs** param. Standings feeders must complete separate auth process using the special button in auth section on web site. This mode can operate in both general and preliminary states supporting logic described in the previous modes. 

Access checks are controlled by filters in **StandingFilters** param block. Available **Modifier** values:
* **eq** - standing EQUAL to specified value
* **lt** - standing LESS THAN specified value
* **gt** - standing GREATER THAN specified value
* **le** - standing LESS THAN OR EQUAL to specified value
* **ge** - standing GREATER THAN OR EQUAL to specified value

**WARNING**: Make sure filters will not overlap numeric standing value to avoid possible conflicts. The bot will process values in the following modifier order: **eq -> le -> ge -> lt -> gt**

### MODE5 - Guest Mode

To enable guest mode just leave **AllowedCorporations** and **AllowedAlliances** params empty. This will allow any applicant to authorize in your bot. If you want to set special guest role for these users then just add corporation with 0 identifier to the **AllowedCorporations** list and specify role in **DiscordRoles** param.

### JackKnife Setup
Considering the above you can build your own "JackKnife" recruitment process for selected group as following:

1. Create auth group with **PreliminaryAuthMode** set to **true**. This will force group to accept all auth requests and enable refresh token fetch. All appllicants will be put on hold for consequent actions.
2. An applicant should confirm his registration in Discord using **!auth confirm CODE** command displayed during auth process. It is needed to bind EVE character to Discord account.

Now the data from the applicants will be available for review in the HRM Module web page.
Decision:
* If you decide to accept applicant then just invite him to your corporation and the bot will automatically auth him in Discord based on **AllowedCorporations** and **AllowedAlliances** params.
* If you decide to decline application you can set **AppInvalidationInHours** param which will delete applications when specified amount of hours has passed, decline them manually in HRM module or by using **!auth decline CODE/ID** command. Additional buttons on the web page will be available in some later release.
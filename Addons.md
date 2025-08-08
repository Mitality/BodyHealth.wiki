## About Addons

Addons are a powerful way to extend the functionality of BodyHealth without relying on third-party plugins. Designed for seamless integration, they allow developers to deeply integrate with BodyHealth to an extend where they can even register additional BodyHealth subcommands and utilize BodyHealth's logging and debugging system.

Addons are located in the `plugins/BodyHealth/addons` directory, where each addon generates its own configuration folder. This setup includes prebuilt methods from the BodyHealth plugin, making it easier to develop and deploy new features. By extending a specialized interface, addons gain access to a variety of integration options and can leverage BodyHealth's API to enhance their capabilities even further.

This addon system was introduced to facilitate the release of new features that may not be suitable for the core BodyHealth experience, allowing users to choose which functionalities they want to include. It also empowers users to publish their own addons, giving them the flexibility to tailor BodyHealth to their specific needs. This approach ensures that you only utilize the resources you require, optimizing server space and CPU usage.

## Official Addons
- **[LocationalArmorAddon](https://modrinth.com/plugin/bodyhealthaddon-locationalarmoraddon)**

## Writing an addon

Writing an addon can be considered even easier than a standalone Java plugin.

Instead of extending the [JavaPlugin](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/plugin/java/JavaPlugin.html) class, they should extend the prebuilt [BodyHealthAddon](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/addons/BodyHealthAddon.java) class and just override the following methods (if needed):
- **onAddonPreEnable()** to execute code as soon as the addon is loaded
- **onAddonEnable()** to execute code when the addon is being enabled
- **onAddonDisable()** to execute code when the addon is being disabled
- **onBodyHealthReload()** to execute code whenever BodyHealth is reloaded

From within this main class, you may also use the following methods:
- **getBodyHealthPlugin()** to get an instance of the BodyHealth plugin
- **getAddonFileManager()** to get BodyHealth's [file manager for addons](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/addons/AddonFileManager.java)
- **getAddonDebug()** to access a universal-use [debug and logging class](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/addons/AddonDebug.java)
- **getAddonInfo()** to retrieve an annotation which will be explained soon
- **getAddonManager()** to retrieve BodyHealth's [addon manager](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/addons/AddonDebug.java) if needed

Listeners can be directly registered/unregistered like this:
- `registerListener(new YourListener())`
- `unregisterListener(new YourListener())`
- `unregisterListeners()`

...and new subcommands can be registered directly too:
- `registerCommand("name", new YourSubCommand())`
- `unregisterCommand("name")`
- `unregisterCommands()`

Even custom effects can be registered here:
- `registerCustomEffect(new YourCustomEffect())`
- `unregisterCustomEffect(new YourCustomEffect())`

*More guidance on how to make custom effects [here](https://github.com/Mitality/BodyHealth/wiki/API#effects)*

To write a subcommand, you don't want to implement CommandExecutor as usual, but the prebuilt [AddonCommand](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/addons/AddonCommand.java) interface instead and implement the following 4 methods if not automatically prompted to by your IDE:
- **boolean execute(CommandSender sender, String[] args) {}** which will be executed when your subcommand is used
- **List<String> tabComplete(CommandSender sender, String[] args)** to provide TAB completions for your subcommand
- **String permission()** which should return a permission node that is required for the subcommand to be suggested
- **boolean playerOnly()** to tell BodyHealth if your command can be used from the console too

Finally, for you addon to be loaded by BodyHealth, you must declare an [AddonInfo](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/addons/AddonInfo.java) annotation right above your Main class decleration:
```
@AddonInfo(
    name = "The name of your addon",
    description = "Your addon's description",
    version = "Its version (e.g. 1.0)",
    author = "Your name ^^"
)
public class Main extends BodyHealthAddon { ...
```

If all of this was a bit much for you, check out the [demo addon](https://github.com/Mitality/BodyHealthDemoAddon) I made
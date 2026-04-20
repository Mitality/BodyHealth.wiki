## About Addons

Addons are a powerful way to extend the functionality of BodyHealth without relying on third-party plugins. Designed for seamless integration, they allow developers to deeply integrate with BodyHealth to an extend where they can even register additional BodyHealth subcommands and utilize BodyHealth's logging and debugging system.

Addons are located in the `plugins/BodyHealth/addons` directory, where each addon generates its own configuration folder. This setup includes prebuilt methods from the BodyHealth plugin, making it easier to develop and deploy new features. By extending a specialized interface, addons gain access to a variety of integration options and can leverage BodyHealth's API to enhance their capabilities even further.

This addon system was introduced to facilitate the release of new features that may not be suitable for the core BodyHealth experience, allowing users to choose which functionalities they want to include. It also empowers users to publish their own addons, giving them the flexibility to tailor BodyHealth to their specific needs. This approach ensures that you only utilize the resources you require, optimizing server space and CPU usage.

## Official Addons
- **[LocationalArmorAddon](https://modrinth.com/plugin/bodyhealthaddon-locationalarmoraddon)**

## Community-maintained addons
- **[[RealisticBodyHealthAddon](https://github.com/tnhzr/RealisticBodyHealth-Addon)](https://github.com/tnhzr/RealisticBodyHealth-Addon)**

## Writing an addon

Writing an addon can be considered even easier than a standalone Java plugin.

Instead of extending the [JavaPlugin](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/plugin/java/JavaPlugin.html) class, they should extend the prebuilt [BodyHealthAddon](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/addons/BodyHealthAddon.java) class and just override the following methods (if needed):
- **onAddonLoad()** to execute code onLoad
- **onAddonEnable()** to execute code when the addon is being enabled
- **onAddonDisable()** to execute code when the addon is being disabled
- **onAddonReload()** to execute code whenever the addon is reloaded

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

## Custom SubCommands
To write a subcommand, you don't want to implement CommandExecutor as usual, but the prebuilt [AddonCommand](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/addons/AddonCommand.java) interface instead:
```
public class MyCustomSubCommand implements AddonCommand {
    
    @Override
    public boolean execute(CommandSender sender, String[] args) {
        return false;
    }

    @Override
    public List<String> tabComplete(CommandSender sender, String[] args) {
        return List.of();
    }

    @Override
    public String permission() {
        return "";
    }

    @Override
    public boolean playerOnly() {
        return false;
    }
    
}
```
- **boolean execute(CommandSender sender, String[] args) {}** will be executed when your subcommand is used
- **List<String> tabComplete(CommandSender sender, String[] args)** can provide TAB completions for your subcommand
- **String permission()** should return a permission node required for the subcommand to be suggested and usable
- **boolean playerOnly()** tells BodyHealth whether your command can be used from the console too

> [!IMPORTANT]
> This is a sub command, so **args[0] is the name of the subcommand itself** and real arguments start at args[1]!<br>
> For a subcommand called "test" (`/bh test hello world`), args[0] would be "test", args[1] "hello" and args[2] "world"

As explained above, you can register your subcommand in your addon's main class like this:
```
@Override
public void onAddonEnable() {
    registerCommand("test", new MyCustomSubCommand()); // register subcommand ("/bodyhealth test")
}
```

## Configuration Files
Managing configuration files is made fairly simple by the AddonFileManager you can retrieve in your main class with `getAddonFileManager()`.

First, ensure that your configuration file exists in the resources directory of your addon:<br>
<img width="187" height="163" alt="image" src="https://github.com/user-attachments/assets/6eb5935c-ce61-4a9a-aee7-e986acae5260" />

Then, in your addon's onAddonEnable method, do the following:
- Save the resource to your addon's dedicated configuration folder with:<br>`getAddonFileManager().saveResource("config.yml", false);`<br>*Saves your config file to `plugins/BodyHealth/addons/AddonName/config.yml`, `false` to not overwrite existing files*
- Update the config file to make sure it is up to date:<br>`getAddonFileManager().updateYamlFile("config.yml", getAddonFileManager().getFile("config.yml"));`<br>*This adds missing options and comments and removes ones that are no longer present in your internal config*
- Retrieve the user's configuration and store it somewhere to use when needed:<br>`FileConfiguration config = getAddonFileManager().getYamlConfiguration("config.yml")`

And that's it! You can do that with any YAML configuration (e.g. language.yml).

## Checking for Updates
After publishing your addon on Modrinth, you can use BodyHealth's built-in UpdateChecker to easily check for new updates.

First, retrieve an UpdateChecker instance for your addon:
```
UpdateChecker updateChecker = new UpdateChecker(
    "MyAwesomeAddon", // The name of your addon
    "my-awesome-addon", // the Modrinth ID of your addon
    getAddonInfo().version() // The current version of your addon
)
```

Now you can easily check for updates once with `updateChecker.checkNow()` and once every X hours with `updateChecker.checkEveryXHours(hours)`
> [!TIP]
> You can use `updateChecker.checkEveryXHours(bodyhealth.config.Config.update_check_interval)` to use the update check interval specified in BodyHealth's config.yml

Finally, to notify admins in-game when an update is available, you can do something like this:
```
public class UpdateNotifyListener implements Listener {

    private final UpdateChecker updateChecker;

    public UpdateNotifyListener(UpdateChecker updateChecker) {
        this.updateChecker = updateChecker;
    }

    @EventHandler
    public void onPlayerJoin(PlayerJoinEvent event) {
        Player player = event.getPlayer();

        if (player.hasPermission("bodyhealth.update-notify") && updateChecker.isUpdateAvailable()) {
            Component prefix = ColorParser.of(Config.prefix).parsePAPIPlaceholders(player).parseLegacy().build();
            Component message = Component.text()
                    .append(prefix)
                    .append(Component.text("A new version of ", NamedTextColor.GREEN))
                    .append(Component.text(updateChecker.getResourceName(), NamedTextColor.GOLD))
                    .append(Component.text(" is available: ", NamedTextColor.GREEN))
                    .append(Component.text("v" + updateChecker.getLatestVersion(), NamedTextColor.GOLD))
                    .appendNewline()
                    .append(Component.text(updateChecker.getUpdateLink(), NamedTextColor.GRAY)
                            .clickEvent(ClickEvent.openUrl(updateChecker.getUpdateLink()))
                            .hoverEvent(HoverEvent.showText(Component.text("Click to open this link in your browser", NamedTextColor.GRAY))))
                    .build();
            Main.getAdventure().player(player).sendMessage(message);
        }
    }
}
```
and register the listener **after you created your UpdateChecker instance** like this:
```
registerListener(new UpdateNotifyListener(updateChecker));
```

### Examples

- [LocationalArmorAddon](https://modrinth.com/plugin/bodyhealthaddon-locationalarmoraddon)
- [DemoAddon](https://github.com/Mitality/BodyHealthDemoAddon)
**Requires at least Java 21**<br /><br />
[![](https://jitpack.io/v/Mitality/BodyHealth.svg)](https://jitpack.io/#Mitality/BodyHealth)
## Maven
```
<repositories>
    <repository>
        <id>jitpack.io</id>
	<url>https://jitpack.io</url>
    </repository>
</repositories>
```
```
<dependency>
    <groupId>com.github.Mitality</groupId>
    <artifactId>BodyHealth</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>
```

## Gradle
```
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
	mavenCentral()
	maven { url 'https://jitpack.io' }
    }
}
```
```
dependencies {
    implementation 'com.github.Mitality:BodyHealth:VERSION'
}
```

## Usage

- **Add BodyHealth as a dependency with maven or gradle by using the code snippets above**

- **Add BodyHealth either as a dependency or soft-dependency to your plugin.yml:**<br />`depend: [BodyHealth]` `softdepend: [BodyHealth]`

- **Check if BodyHealth is enabled via the PluginManager and interact with the BodyHealthAPI class**<br />`if (Bukkit.getPluginManager().isPluginEnabled("BodyHealth")) BodyHealthAPI.getInstance().doSomething()`

While it's technically possible to interact with each class directly, this isn’t the intended approach. Instead, you should use the [BodyHealthAPI](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/BodyHealthAPI.java) class, specifically designed for seamless integration with external software. It provides a range of methods to retrieve and adjust health for each body part and player, ensuring smooth interaction with BodyHealth without causing internal conflicts.

## Events

- **[BodyPartHealthChangeEvent](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/events/BodyPartHealthChangeEvent.java) »** Called whenever the health value (PERCENT!) of any [BodyPart](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/core/BodyPart.java) of any player is changed.
- **[BodyPartStateChangeEvent](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/events/BodyPartStateChangeEvent.java) »** Called whenever any [BodyPart](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/core/BodyPart.java) of any player changes its [BodyPartState](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/core/BodyPartState.java)<br />(may be null when a player joins/leaves or the system is reloaded)

## Effects

To register your own custom effects, you first need to make an effect that implements the BodyHealthEffect interface:
```
public class MyCustomEffect implements BodyHealthEffect {

    @Override
    public EffectType getEffectType() {
        return null;
    }

    @Override
    public String getIdentifier() {
        return "";
    }

    @Override
    public String getUsage() {
        return "";
    }

    @Override
    public void onApply(Player player, BodyPart part, String[] args, boolean isRecovery) {

    }

    @Override
    public void onRemove(Player player, BodyPart part, String[] args, boolean isRecovery) {

    }

}
```
- **BodyHealthEffect#getEffectType** should return the [EffectType](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/effects/EffectType.java) of your effect.
  - **PERSISTENT** for effects that are active as long as the condition is met (e.g. prevent jumping **as long as** the left leg is at 0% HP)
  - **ONE_TIME** for effects that execute one time when the condition is met (e.g. `COMMAND`)
  - **META** for effects that trigger other effects (e.g. `DELAYED / 1s / OTHER_EFFECT[...]`)
- **BodyHealthEffect#getIdentifier** should return the identifier of your effect (e.g. "MY_CUSTOM_EFFECT")
- **BodyHealthEffect#getUsage** should return the full usage of your effect with parameters (e.g. "MY_CUSTOM_EFFECT / \<time\> / \<amount\>")
- **BodyHealthEffect#onApply/onRemove** is called by BodyHealth whenever the effect is applied/removed, so that's where your main effect logic goes.
> [!TIP]
> If you're still unsure how to do stuff, check how BodyHealth's built-in effects do it [here](https://github.com/Mitality/BodyHealth/tree/main/src/main/java/bodyhealth/effects/effect)

Got your effect set up? Great! Then it's now time to register it with BodyHealth's API:
```
/* in your plugin's main class */
@Override
public void onEnable() {
    if (Bukkit.getPluginManager().isPluginEnabled("BodyHealth")) {
        BodyHealthAPI.getInstance().registerCustomEffect(new MyCustomEffect());
    }
}
```
And just like that, your effect is usable in BodyHealth's effect config!
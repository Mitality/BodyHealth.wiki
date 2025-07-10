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

- **Check if BodyHealth is enabled via the PluginManager and interact with the BodyHealthAPI class**

While it's technically possible to interact with each class directly, this isn’t the intended approach. Instead, you should use the [BodyHealthAPI](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/BodyHealthAPI.java) class, specifically designed for seamless integration with external software. It provides a range of methods to retrieve and adjust health for each body part and player, ensuring smooth interaction with BodyHealth without causing internal conflicts.

## Events

- **[BodyPartHealthChangeEvent](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/events/BodyPartHealthChangeEvent.java) »** Called whenever the health value (PERCENT!) of any [BodyPart](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/core/BodyPart.java) of any player is changed.
- **[BodyPartStateChangeEvent](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/api/events/BodyPartStateChangeEvent.java) »** Called whenever any [BodyPart](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/core/BodyPart.java) of any player changes its [BodyPartState](https://github.com/Mitality/BodyHealth/blob/main/src/main/java/bodyhealth/core/BodyPartState.java)<br />(may be null when a player joins/leaves or the system is reloaded)
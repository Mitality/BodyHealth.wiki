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
    implementation 'com.github.Mitality:BodyHealth:1.5.0'
}
```

You can see the latest version here: [![](https://jitpack.io/v/Mitality/BodyHealth.svg)](https://jitpack.io/#Mitality/BodyHealth)
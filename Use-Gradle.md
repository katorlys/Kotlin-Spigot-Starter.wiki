We use Gradle build tool in this template.

## Build
To compile and build the JAR file, execute the following command:
```shell
./gradlew shadowJar
```
To clear the build output, execute:
```shell
./gradlew clean
```

## Update
### Gradle
Navigate to [`gradle/wrapper/gradle-wrapper.properties`](https://github.com/katorlys/Kotlin-Spigot-Starter/blob/main/gradle/wrapper/gradle-wrapper.properties), and update `xxx` to the latest Gradle version in the line `distributionUrl=https\://services.gradle.org/distributions/gradle-xxx-bin.zip`.
### Kotlin
Navigate to [`build.gradle.kts`](https://github.com/katorlys/Kotlin-Spigot-Starter/blob/main/build.gradle.kts) and update `xxx` to the latest Kotlin version in the line `kotlin("jvm") version "xxx"`.

## Modify properties
All variables used in [`build.gradle.kts`](https://github.com/katorlys/Kotlin-Spigot-Starter/blob/main/build.gradle.kts) are defined in [`gradle.properties`](https://github.com/katorlys/Kotlin-Spigot-Starter/blob/main/gradle.properties) and can be easily modified.
- `spigotVersion`: All Spigot versions can be found here: https://hub.spigotmc.org/nexus/content/repositories/snapshots/org/spigotmc/spigot-api/
- `pluginApi`: The latest major version of Minecraft

## Use plugins
- [Minecrell's plugin-yml](https://github.com/Minecrell/plugin-yml): Automatically generates the Bukkit `plugin.yml`.  
- [johnrengelman's shadow](https://github.com/GradleUp/shadow): Packages dependencies into the final plugin JAR.
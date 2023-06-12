We use Gradle build tool in this template.

## Update
### Gradle
Due to the fast iteration of Gradle build tool, we may not be able to use the latest version of Gradle. However, you can keep it up-to-date by yourself.  
Just go to [`gradle/wrapper/gradle-wrapper.properties`](https://github.com/katorlys/Kotlin-Spigot-Starter/blob/main/gradle/wrapper/gradle-wrapper.properties), and change `xxx` to the latest gradle version in `distributionUrl=https\://services.gradle.org/distributions/gradle-xxx-bin.zip`.
### Kotlin
Go to [`build.gradle.kts`](https://github.com/katorlys/Kotlin-Spigot-Starter/blob/main/build.gradle.kts) and change `xxx` to the latest Kotlin version in  `kotlin("jvm") version "xxx"`

## Modify properties
All variable used in [`build.gradle.kts`](https://github.com/katorlys/Kotlin-Spigot-Starter/blob/main/build.gradle.kts) are defined in [`gradle.properties`](https://github.com/katorlys/Kotlin-Spigot-Starter/blob/main/gradle.properties), and you can modify them easily.

- `spigotVersion`: Find all Spigot versions here: https://hub.spigotmc.org/nexus/content/repositories/snapshots/org/spigotmc/spigot-api/
- `pluginApi`: The latest Minecraft major version

## Use plugins
- [Minecrell's plugin-yml](https://github.com/Minecrell/plugin-yml): Automatic Bukkit `plugin.yml` generation.  
- [johnrengelman's shadow](https://github.com/johnrengelman/shadow): Packing the dependencies into the plugin final jar.
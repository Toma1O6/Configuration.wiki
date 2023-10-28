This project is not hosted in separate maven repository, so we will use curseforge. First you need to add following repository to `repositories` block in your `build.gradle` file.
```
repositories {
    maven { url "https://www.cursemaven.com" }
}
```
and add dependency

**FORGE**
```
dependencies {
    implementation fg.deobf("curse.maven:configuration-444699:<FILE ID>")
}
```
You also need to have mixins enabled so the configuration mixin file is remapped correctly - See issue [#8](https://github.com/Toma1O6/Configuration/issues/8)
```
buildscript {
    repositories {
        // Add mixin repository
        maven { url = 'https://repo.spongepowered.org/repository/maven-public/' }
    }
    dependencies {
        // Add mixin dependency
        classpath 'org.spongepowered:mixingradle:0.7-SNAPSHOT'
    }
}
// Add mixin plugin
apply plugin: 'org.spongepowered.mixin'
```
**FABRIC**
```
dependencies {
    modImplementation "curse.maven:configuration-44699:<FILE ID>"
}
```

- Refresh your gradle project
---

File IDs (can be found on curseforge when you click on specific file - its the last component of URL)

Or if you don't want to use curseforge maven, you can download the .jar file, put it into `libs` folder in your project (or name it whatever you want) and declare flatdir repository
```
repositories {
    flatDir {
        dir 'libs'
    }
}

dependencies {
    implementation fg.deobf("dev.toma.configuration:configuration-forge-1.19.2:2.0.0") // FORGE
    modImplementation "dev.toma.configuration:configuration-fabric-1.19.2:2.0.0" // FABRIC
}
```
## Additional notes
It's worth also downloading sources which contain documentation on methods and it will make your development much better.
Sources can be found under [Releases](https://github.com/Toma1O6/Configuration/releases)
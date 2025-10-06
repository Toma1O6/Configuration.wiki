### Project setup
First add maven repository into your root project `build.gradle` and into all subprojects
```groovy
repositories {
    maven {
        name 'Configuration'
        url 'https://api.repsy.io/mvn/toma/public/'
    }
    maven {
        name 'Configuration backup maven'
        url 'https://repo.repsy.io/mvn/toma/public/'
    }
}
```

**(This step is relevant only for multiloader setups)** Now add relevant `compileOnly` dependency for each subproject, starting with `common` module - `/common/build.gradle`
```groovy
dependencies {
    // Configuration library
    compileOnly "dev.toma.configuration:configuration-${project.minecraft_version}:${project.configuration_version}-common"
}
```
And now for each subproject (we will use Neoforge in this example, but the same applies for the remaning mod loaders) -
`neoforge/build.gradle`
```groovy
dependencies {
    // Configuration library
    implementation "dev.toma.configuration:configuration-${project.minecraft_version}:${project.configuration_version}-neoforge"
}
```
Then repeat the same process for each subproject, but do not forget to change the version suffix to relevant mod loader.

***

In case the maven repository is not available for some reason, you can use built `jar` file from [Releases tab](https://github.com/Toma1O6/Configuration/releases) (common module) along with dependency to `jar` file from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/configuration/files) using [CurseMaven](https://github.com/Toma1O6/Configuration/wiki/Project-setup-(Multi%E2%80%90loader))
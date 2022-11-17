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
**FABRIC**
```
dependencies {
    modImplementation "curse.maven:configuration-44699:<FILE ID>"
}
```

- Refresh your gradle project
---

File IDs (can be found on curseforge when you click on specific file - its the last component of URL)

## Additional notes
It's worth also downloading sources which contain documentation on methods and it will make your development much better.
Sources can be found under [Releases](https://github.com/Toma1O6/Configuration/releases)
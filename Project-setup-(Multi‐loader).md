Since 1.21.x, this library is now fully multiloader compatible. This means that you only need to depend on common package and you will be able to implement this library for any mod loader from supported mod loaders.

### Supported modloaders
* Neoforge
* Fabric
* Forge

## Setup
Navigate into your `build.gradle` in `common` module and declare repository and add dependency. Since the common package for this library is not available within any maven repository, you will need to manually download it and add it into your project as flatDir repo.

### Declare repository
In `repositories` block add `https://www.cursemaven.com` maven url, like this.
```
repositories {
    flatDir {
        dir "./libs"
    }
}
```

### Add dependency
Then create `libs` directory within your common module - `common/libs/` and download the common package from [Releases page](https://github.com/Toma1O6/Configuration/releases) into this directory. So the result project structure should look like this `<your project>/common/libs/configuration-common-<mc-version>-<version>.jar`.

Now we need to add this jar as compileOnly dependency - navigate into dependencies block and add it
```
dependencies {
    compileOnly "dev.toma.configuration:configuration-common-${minecraft_version}:${configuration_version}"
}
```

## Adding to subprojects for testing
You will need to include the loader specific jar file for each subproject as is Fabric,Forge,Neoforge, as each platform uses different mod discovery method. Please refer to the [single loader project setup guide](https://github.com/Toma1O6/Configuration/wiki/Project-setup-(Single%E2%80%90Loader)) for each of your subprojects
Head to your created class which is annotated with `@Config` annotation and implements `IConfigPlugin` <br/>
`IConfigPlugin` requires implementation of few methods, so we're going to implement all of them and explain what they do.

Since `IConfigPlugin` extends `IModID` interface, there's one really easy method to implement:
### `getModID`
You just simply return your mod ID here, which you most likely have stored as constant somewhere. This is required, because the ID is used to match parsed config object to your plugin. And it is also used to obtain mod container to setup extension point for enabling the Config button in Mods menu. If you use anything else than your mod ID, you will lose access to UI!

***

Now lets take a look at few default methods. First one is:
### `getConfigFileName`
You can override this method and return your custom name for config file. By default it is the same as your mod ID.

***

Last default method is
### `setupClient`
This method is called on **`CLIENT SIDE`** and references client only classes so please keep this in mind and act accordingly - like invoking helper method in client only class.

***

And we have reached the last and the most important method for you and your config
### `buildConfig`
Inside this method you should create instances of your config types and assign them. This method supplies one parameter - `IConfigWriter`. All config types must be instanciated by the writer, as it's creating config structure internally. <br/>
<br/>
<br/>
Next tutorial is *[Creating basic data types](https://github.com/Toma1O6/Configuration/wiki/Creating-basic-data-types)* where we will add primitive types into our little config.
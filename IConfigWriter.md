ConfigWriter is absolutely fundamental for all configs. It handles config type creation and stores it internally with all other configs. <br/>
Instance is provided to you by `IConfigPlugin#buildConfig` and `IObjectSpec#getWriter` methods. <br/>

Provides many methods for creating `IConfigType` instances of which most of them are straightforward. However there is one special method which you'll use when you have custom `IConfigType` implementation and that is

### `IConfigWriter#write(IConfigType)`
Allows you to insert any `IConfigType` implementation into internal structure. This is called by all it's other methods (in vanilla implementation)
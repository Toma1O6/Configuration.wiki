Object containing all required data for construction of new `ObjectType`s such as `ID`, `description` and `IConfigWriter` implementation for internal structure building.

`IConfigWriter` is all you care about with this object as it's needed for structure building. <br/>
You can obtain it easily by calling `IObjectSpec#getWriter` and you're good to go.

This object will be supplied to you when you're invoking `IConfigWriter#writeObject(Function<IObjectSpec, T>, String, String...)` method.
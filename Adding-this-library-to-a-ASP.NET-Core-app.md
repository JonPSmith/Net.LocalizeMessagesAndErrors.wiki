Adding the [Net.LocalizeMessagesAndErrors's](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors) `DefaultLocalizer` and `SimpleLocalizer` is done by two extension methods provided by the library. Here are the details of registering these localizers on startup.

Both localizers use the .NET localization `IStringLocalizer<TResource>` service to access languages different from the _default culture_ provided when registering the `IDefaultLocalizer<TResource>` service. Note that if you don't set up the .NET localization, the the localizers still work, but will always provides the default messages. This is useful if you are building a NuGet package that uses LocalizeMessagesAndErrors localizers, as the package will work without having to set up the .NET localization and resource files.

### Adding the `IDefaultLocalizer` service

Within the section of the `Program` class where services are registered to the .NET dependency injection stage you need to use the `RegisterDefaultLocalizer` extension method to register the `IDefaultLocalizer<>` and `IDefaultLocalizerFactory` services, as seen below.

```c#
builder.Services.RegisterDefaultLocalizer("en", supportedCultures);
```
You have to add information for the two parameters:

1. `defaultCulture`, which sets the culture of the messages you provide. If the user's culture matches the `defaultCulture`, then the messages used with the DefaultLocalizer or SimpleLocalizer already contain the correct message.
2. `supportedCultures`, which should contain the cultures your application supports. This list of supported cultures comes from the .NET localization setup (see [Configure middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization#localization-middleware) code).  This makes sure that a warning is logged if a resource file/lookup fails on supported cultures (otherwise you could get lots of logs for cultures that you don't support. _NOTE: if you set the `supportedCultures` to null, then it will log a warning on any missing resource / lookup.

### Adding the `ISimpleLocalizer` as a service

Within the section of the `Program` class where services are registered to the .NET dependency injection stage you need to use the `RegisterSimpleLocalizer` extension method to register the `ISimpleLocalizer<>` and `ISimpleLocalizerFactory` services, as seen below.
  
```c#
builder.Services.RegisterSimpleLocalizer<HomeController>();
```

You need to define the TypeParam in the method which is used to define the _Resource class_. For instance, the registering code show above the `SimpleLocalizer` would use a `IDefaultLocalizer<HomeController>`, which defines part of the resource file's name.

You can alter the prefix of the localize key using the options. The code below would 

```c#
builder.Services.RegisterSimpleLocalizer<HomeController>(
    options => options.PrefixKeyString = "NewPrefix" );
```

**NOTE**: The `SimpleLocalizer` uses the `IDefaultLocalizer<>` settings, such as the `defaultCulture` and `supportedCultures`


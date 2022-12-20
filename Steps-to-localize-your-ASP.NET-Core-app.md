I didn't find it obvious how to set up .NET localization in ASP.NET Core, so here is a quick list of what you have to set up to help you. The information is already out there, so this is a list of links to Microsoft documentation.

1. [Configure localization](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization#make-the-apps-content-localizable) which sets up the localization services and the name of the folder that holds the _resource files_ (see step 3).  
2. [Configure middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization#localization-middleware) which sets up what cultures you want to support, and ways to get the user's culture.
3. [Add the resource files you need](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization#resource-files) where each resource file that has a filename of `{typeof(TResource).{culture name of entries}.resx` 

**NOTE**: If you are using the `DefaultLocalizer` and `SimpleLocalizer` for all the localization, then you won't need a resource file for the _defaultCulture_ messages, as the strings / FormattableStrings used in these services already have the correct message.

If you want examples of adding localization to an ASP.NET Core app, then have a look at:

- [The `Startup` in Microsoft's example code](https://github.com/dotnet/AspNetCore.Docs/blob/main/aspnetcore/fundamentals/localization/sample/2.x/Localization/Startup.cs). Note this old, (netcoreapp2.1) but localization haven't changed.
- [The `Program` in my .NET 6 example](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Program.cs) in the Net.LocalizeMessagesAndErrors repo.









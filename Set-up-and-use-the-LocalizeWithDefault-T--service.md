This document shows how to set up and use the `LocalizeWithDefault<T>` service. The code is taken from the [ASP.NET Core LocalizedWebApp](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/tree/main/LocalizedWebApp). The stages are:

1. Set up the .NET localization features

The `LocalizeWithDefault<T>` service uses the .NET localization `IStringLocalizer<T>`, so you need to add extra code to your Program class. There are different ways to set this up. Here are the ASP.NET Core documentation for the various approaches:

- [Select the language/culture for each HTTP request](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization#implement-a-strategy-to-select-the-languageculture-for-each-request) 
- [User can set culture via cookie](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization#cookierequestcultureprovider]

NOTE: The LocalizedWebApp in this repo uses the "select on each HTTP request" approach - see [LocalizedWebApp Program](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Program.cs) code, which has regions around the added code to set up localization 
I found the 


This document shows how to set up and use the `LocalizeWithDefault<TResource>` service. The code is taken from the [ASP.NET Core LocalizedWebApp](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/tree/main/LocalizedWebApp) (but  localization works in any sort of .NET application). The stages for a ASP.NET Core application are:

- [1. Set up the .NET localization features](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Set-up-and-use-the-LocalizeWithDefault-service)
- [2. Set up the localization resource files](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Set-up-and-use-the-LocalizeWithDefault-service#2-set-up-the-localization-resource-files)
- [3. Register the LocalizeWithDefault<TResource> service](
https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Set-up-and-use-the-LocalizeWithDefault-service#3-register-the-localizewithdefaulttresource-service)
- [4. Get an instance of the `LocalizeWithDefault<TResource>` service](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Set-up-and-use-the-LocalizeWithDefault-service#4-get-an-instance-of-the-localizewithdefaulttresource-service)

### 1. Set up the .NET localization features

The `LocalizeWithDefault<TResource>` service uses the .NET localization `IStringLocalizer<TResource>`, so you need to add extra code to your Program class. There are different ways to set this up. Here are the ASP.NET Core documentation for the various approaches:

- [Select the language/culture for each HTTP request](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization#implement-a-strategy-to-select-the-languageculture-for-each-request) 
- [User can set culture via cookie](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization#cookierequestcultureprovider)

NOTE: The LocalizedWebApp in this repo uses the "select on each HTTP request" approach - see [LocalizedWebApp `Program`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Program.cs) code, which has regions around the added code to set up localization.

### 2. Set up the localization resource files

You need to add resource files to your application containing the **extra** languages / cultures you want to support. Here is a link to Microsoft's documentation about [resource files](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization#resource-files). 

- Folder to hold the resource files is defined by the `AddLocalization(options => options.ResourcesPath = "FolderName")
- Name of a resource file is made up of the `{TResource.FullName}.{culture name}.resx` - see files in the [LocalizedWebApp's Resource Folder](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/tree/main/LocalizedWebApp/Resources) for an example.

_NOTE: You don't have to provide a resource file for the default culture you use in the `LocalizeWithDefault<TResource>` methods._

### 3. Register the `LocalizeWithDefault<TResource>` service

You need to register the `LocalizeWithDefault<TResource>` service. This can be done by adding the code shown below to your application's  `Program`class. 

```c#
builder.Services.AddSingleton(typeof(ILocalizeWithDefault<>), typeof(LocalizeWithDefault<>));
```

### 4. Get an instance of the `LocalizeWithDefault<TResource>` service

You need to use dependency injection (DI) to get an instance of the `LocalizeWithDefault<TResource>`. The `TResource` in the `LocalizeWithDefault<TResource>` should be a class  which is used to define the start of the name of the resource files - in the example code below the `HomeController` class is used, which means the resource files will start with the `Fullname` of the `HomeController`.

```c#
private readonly ILocalizeWithDefault<HomeController> _localizer;

public LocalizeWithDefaultController(ILocalizeWithDefault<HomeController> localizer)
{
    _localizer = localizer;
}
```








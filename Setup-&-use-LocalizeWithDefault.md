This document shows how to set up and use the `LocalizeWithDefault<TResource>` service. The code is taken from the [ASP.NET Core LocalizedWebApp](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/tree/main/LocalizedWebApp) (but  localization works in any sort of .NET application). The stages for a ASP.NET Core application are:

- [1. Set up the .NET localization features](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Set-up-and-use-the-LocalizeWithDefault-service)
- [2. Set up the localization resource files](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Set-up-and-use-the-LocalizeWithDefault-service#2-set-up-the-localization-resource-files)
- [3. Register the LocalizeWithDefault<TResource> service](
https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Set-up-and-use-the-LocalizeWithDefault-service#3-register-the-localizewithdefaulttresource-service)
- [4. Get an instance of the `LocalizeWithDefault<TResource>` service](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Set-up-and-use-the-LocalizeWithDefault-service#4-get-an-instance-of-the-localizewithdefaulttresource-service)
- [5. Using the `LocalizeWithDefault<TResource>` methods](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Set-up-and-use-the-LocalizeWithDefault-service#5-using-the-localizewithdefaulttresource-methods):
   - [`LocalizeStringMessage` method](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Set-up-and-use-the-LocalizeWithDefault-service#localizestringmessage-method)
   - [`LocalizeFormattedMessage` method](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Set-up-and-use-the-LocalizeWithDefault-service#localizeformattedmessage-method)

_NOTE: The [LocalizedWebApp](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/tree/main/LocalizedWebApp) in this repo contains an example of using the `LocalizeWithDefault<TResource>` service, and has examples of using the `IStringLocalizer<TResource>` so you can see the differences between them._ 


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

### 5. Using the `LocalizeWithDefault<TResource>` methods

There are two methods:

#### `LocalizeStringMessage` method

This takes in a string message and is used where you don't have any dynamic values in your message. The code below shows an example using this method, taken from the [LocalizeWithDefaultController](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/LocalizeWithDefaultController.cs) in this repro.

```
public IActionResult StringMessage()
{
    return View((object)_localizer.LocalizeStringMessage(
        "ExampleMessage".MethodLocalizeKey(this), // creates a localizeKey of "StringMessage_ExampleMessage"
        "en",                                     //defines the culture of the default message
        "Hello from me!"                          //static Message, using string
    ));
}
```


#### `LocalizeFormattedMessage` method

This takes in a `FormattableString` message and is used where you need to add dynamic values, which won't be transalted, in your message. The code below shows an example using this method, taken from the [LocalizeWithDefaultController](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/LocalizeWithDefaultController.cs) in this repro.

```c#
public IActionResult Index()
{
    var nameOfService = nameof(IStringLocalizer);
    var cultureName = Thread.CurrentThread.CurrentUICulture.Name;

    return View((object)_localizer.LocalizeFormattedMessage(
        "ExampleMessage".MethodLocalizeKey(this),  //Creates a localizeKey of "Index_ExampleMessage"
        "en",                                      //Defines the culture of the default message
        $"Localized via {nameOfService} service with culture '{cultureName}'." //Message with dynamic entries
    ));
}
```






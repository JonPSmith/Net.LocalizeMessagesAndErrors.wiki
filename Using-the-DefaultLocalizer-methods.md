The `IDefaultLocalizer<TResource>` service has only two methods:

- [`LocalizeStringMessage` method](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Using-the-DefaultLocalizer-methods#localizestringmessage-method), which handles string messages, e.g. "Welcome"
- [`LocalizeFormattedMessage` method](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Using-the-DefaultLocalizer-methods#localizeformattedmessage-method), which handles messages dynamic message, e.g. "The date is {DateTime.Now:d}"

_NOTE: The [LocalizedWebApp](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/tree/main/LocalizedWebApp) in this repo contains an example of using the `DefaultLocalizer<TResource>` service in the [`DefaultLocalizerController`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/DefaultLocalizerController.cs), which you can compare with .NET localization service, `IStringLocalizer<TResource>` in the [`StringLocalizerController`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/StringLocalizerController.cs) to see the differences between them._ 

## Getting an instance of the `IDefaultLocalizer` service

The `IDefaultLocalizer<TResource>` and `IDefaultLocalizerFactory` services has two methods which are described later, but first you need to get an instance of the service via dependency injection (DI). You can obtain an instance of the `IDefaultLocalizer` service via dependency injection (DI). There are two approaches.

### Getting an instance of the `IDefaultLocalizer<TResource>` service

The code to obtain an instance of the service allows you to define the _resource class_ which will define what resource file groups that hold the messages in different languages. The code below (taken from the [DefaultLocalizerController](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/DefaultLocalizerController.cs) in this repro), shows creating an instance that uses the `HomeController` class as the resource class.

```c#
public class DefaultLocalizerController : Controller
{
    private readonly IDefaultLocalizer<HomeController> _localizer;

    public DefaultLocalizerController(IDefaultLocalizer<HomeController> localizer)
    {
        _localizer = localizer;
    }
    //rest of the code left out
```

### Obtaining `IDefaultLocalizer` service via the `IDefaultLocalizerFactory` service

If you many projects in your ASP.NET Core application the `IDefaultLocalizer<TResource>` doesn't work because the resource class has to be in the ASP.NET Core project (and other projects can't access that class). In these cases you need the `IDefaultLocalizerFactory` service to handle this case by creating an instance of the `IDefaultLocalizer` linked to the class in your ASP.NET Core project. 

The code below shows how to pass the ASP.NET Core project’s resource class’s Type via some form or options and then using the IDefaultLocalizerFactory to obtain an IDefaultLocalizer instance linked to the correct resource file in the ASP.NET Core project 

```c#
public class MyBackendCode 
{
    private readonly IDefaultLocalizer _defaultLocalizer;

    /// <summary>
    /// ctor
    /// </summary>
    public MyBackendCode(MyOptions options,
        IDefaultLocalizerFactory factory)
    {
        _localizeDefault = factory.Create(
            options.BackendResourceType) 
    }
    //… rest of class left out
}
```

## Using the `IDefaultLocalizer` service in your application

The `IDefaultLocalizer` service has methods to show a string, where the content is static, or using `FormattableString` that let you provide dynamic parts, e.g. $"Date is {DateTime.Now:M}" 

### `LocalizeStringMessage` method

This takes in a string message and is used where you don't have any dynamic values in your message. The code below shows an example using this method, taken from the [DefaultLocalizerController](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/DefaultLocalizerController.cs) in this repro.

```c#
public IActionResult StringMessage()
{
    return View((object)_localizer.LocalizeStringMessage(
        "ExampleMessage".MethodLocalizeKey(this),
        "Hello from me!" //static Message, using string
    ));
}
```

If you have a long string you can have multiple string, using `+` to concatenate the string, e.g.

```c#
var localizedMessage = _localizer.LocalizeStringMessage(
   "ExampleMessage".MethodLocalizeKey(this),
    "If you have a long message then you can " +
    "concatenate the strings with a +"); 
```

### `LocalizeFormattedMessage` method

This takes in a `FormattableString` message and is used where you need to add dynamic values, which won't be translated, in your message. The code below shows an example using this method, taken from the [DefaultLocalizerController](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/DefaultLocalizerController.cs) in this repro.

```c#
public IActionResult Index()
{
    var nameOfService = nameof(IStringLocalizer);
    var cultureName = Thread.CurrentThread.CurrentUICulture.Name;

    return View((object)_localizer.LocalizeFormattedMessage(
        "ExampleMessage".MethodLocalizeKey(this),
        $"Localized via {nameOfService} service with culture '{cultureName}' on {DateTime.Now:M}."
    ));
}
```

If you have a long string you can have multiple `FormattableString`s, then you can have multiple `FormattableString`s and the code will concatenate the Formatted data. 

```c#
var localizedMessage = _localizer.LocalizeFormattedMessage(
   "ExampleMessage".LocalizeFormattedMessage(this),
    $"Localized via {nameOfService} service with culture ",
    $"'{cultureName}' on {DateTime.Now:M}"); 
```

## How it finds messages in other languages

The method's take in a message in the language (known as _default culture_) that is set when the localizers are registered.  But if the user's culture is different to the default culture, then the `IDefaultLocalizer<TResource>` service will ask the .NET `IStringLocalizer<TResource>` to lookup the localized message held in the resource file. To do this it needs:

1. A _resource class_ to define the group of resource files to look at. This is defined by the `<TResource>` of the interface when obtaining the `IDefaultLocalizer<TResource>` service.
2. The user's _culture_, which is provided by the .NET localization code, to define the other part of the resource file name.
3. The _localize key_, which is provided by the the localize key extension methods, which are covered in [this section](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Accessing-a-localized-message#list-of-localize-key-extension-methods) of the [Accessing a localized message](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Accessing-a-localized-message) document.


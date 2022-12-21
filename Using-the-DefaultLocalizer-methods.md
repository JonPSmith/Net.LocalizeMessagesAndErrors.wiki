The `IDefaultLocalizer<TResource>` service has only two methods:

- [`LocalizeStringMessage` method](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Using-the-DefaultLocalizer-methods#localizestringmessage-method), which handles string messages, e.g. "Welcome"
- [`LocalizeFormattedMessage` method](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Using-the-DefaultLocalizer-methods#localizeformattedmessage-method), which handles messages dynamic message, e.g. "The date is {DateTime.Now:d}"

_NOTE: The [LocalizedWebApp](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/tree/main/LocalizedWebApp) in this repo contains an example of using the `DefaultLocalizer<TResource>` service in the [`DefaultLocalizerController`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/DefaultLocalizerController.cs), which you can compare with .NET localization service, `IStringLocalizer<TResource>` in the [`StringLocalizerController`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/StringLocalizerController.cs) to see the differences between them._ 

### Getting an instance of the `IDefaultLocalizer<TResource>` service

The `IDefaultLocalizer<TResource>` service has two methods which are described later, but first you need to get an instance of the service via dependency injection (DI). The code to obtain an instance of the service allows you to define the _resource class_ which will define what resource file groups that hold the messages in different languages. The code below (taken from the [DefaultLocalizerController](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/DefaultLocalizerController.cs) in this repro), shows creating an instance that uses the `HomeController` class as the resource class.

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

_NOTE: The `SimpleLocalizer` has one resource class, which is registered on startup, while the `DefaultLocalizer` can have many resource files._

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
The `LocalizeWithDefault<TResource>`service has only two methods:

- [`LocalizeStringMessage` method](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Using-the-LocalizeWithDefault-methods#localizestringmessage-method), which handles string messages, e.g. "Welcome"
- [`LocalizeFormattedMessage` method](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Using-the-LocalizeWithDefault-methods#localizeformattedmessage-method), which handles messages dynamic message, e.g. "The date is {DateTime.Now:d}"

_NOTE: The [LocalizedWebApp](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/tree/main/LocalizedWebApp) in this repo contains an example of using the `LocalizeWithDefault<TResource>` service in the [`LocalizeWithDefaultController`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/LocalizeWithDefaultController.cs), which you can compare with .NET localization service, `IStringLocalizer<TResource>` in the [`StringLocalizerController`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/StringLocalizerController.cs) to see the differences between them._ 

### `LocalizeStringMessage` method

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

If you have a long string you can have multiple string, using `+` to concatenate the string, e.g.

```c#
var localizedMessage = _localizer.LocalizeStringMessage(
   "ExampleMessage".MethodLocalizeKey(this), "en",
    "If you have a long message then you can " +
    "concatenate the strings with a +"); 
```

### `LocalizeFormattedMessage` method

This takes in a `FormattableString` message and is used where you need to add dynamic values, which won't be transalted, in your message. The code below shows an example using this method, taken from the [LocalizeWithDefaultController](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/LocalizeWithDefaultController.cs) in this repro.

```c#
public IActionResult Index()
{
    var nameOfService = nameof(IStringLocalizer);
    var cultureName = Thread.CurrentThread.CurrentUICulture.Name;

    return View((object)_localizer.LocalizeFormattedMessage(
        "ExampleMessage".MethodLocalizeKey(this),  //Creates a localizeKey of "Index_ExampleMessage"
        "en",                                      //Defines the culture of the default message
        //Message with dynamic entries
        $"Localized via {nameOfService} service with culture '{cultureName}' on {DateTime.Now:M}." 
    ));
}
```

If you have a long string you can have multiple `FormattableString`s, then you can have multiple `FormattableString`s and the code will concatenate the Formatted data. 

```c#
var localizedMessage = _localizer.LocalizeFormattedMessage(
   "ExampleMessage".LocalizeFormattedMessage(this), "en",
    $"Localized via {nameOfService} service with culture ",
    $"'{cultureName}' on {DateTime.Now:M}"); 
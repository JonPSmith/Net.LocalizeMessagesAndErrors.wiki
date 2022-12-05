The `LocalizeWithDefault<TResource>`service has only two  


- [`LocalizeStringMessage` method](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Using-the-LocalizeWithDefault-methods#localizestringmessage-method), which handles messages that don't have dynamic parts in the message, e.g. "Welcome"
- [`LocalizeFormattedMessage` method](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Using-the-LocalizeWithDefault-methods#localizeformattedmessage-method), which handles messages that have dynamic parts in the message, e.g. "The date is {DateTime.Now:d}"



### `LocalizeStringMessage` method

This takes in a string message and is used where you don't have any dynamic values in your message. The code below shows an example using this method, taken from the [LocalizeWithDefaultController](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/LocalizeWithDefaultController.cs) in this repro.

```
public IActionResult StringMessage()
{
    return View((object)_localizer.LocalizeStringMessage(
        "ExampleMessage".MethodLocalizeKey(this), // creates a localizeKey of "StringMessage_ExampleMessage"
        "en-US",                                     //defines the culture of the default message
        "Hello from me!"                          //static Message, using string
    ));
}
```

If you have a long string you can have multiple string, using `+` to concatenate the string, e.g.

```c#
var localizedMessage = _localizer.LocalizeStringMessage(
   "ExampleMessage".MethodLocalizeKey(this), "en-US",
    "If you have a long message then you can " +
    "concatenate the strings with a +"); 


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

If you have a long string you can have multiple `FormattableString`s, then you can have multiple `FormattableString`s

```c#
var localizedMessage = _localizer.LocalizeFormattedMessage(
   "ExampleMessage".LocalizeFormattedMessage(this), "en-US",
    $"Localized via {nameOfService} service with culture ",
    $"'{cultureName}' on date {DateTime.Now:d}"); 
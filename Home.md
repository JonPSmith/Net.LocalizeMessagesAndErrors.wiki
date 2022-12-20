## Welcome to the Net.LocalizeMessagesAndErrors documentation 

This library provides extra code to make it easier to support in different languages in your .NET application (_known as [localization](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization#make-the-apps-content-localizable) in .NET_). The code in this library provide _wraps_ the .NET's localization services with a nicer front-end that makes the localization parts easier to code and  understand.

**See the sidebar on the right for more detailed documentation.**

The key feature of this library is that it allows you to provide the text in your default language for every situation, and that will be provided if the user's culture matches your default language culture. However, if the user's culture doesn't match it will use the .NET's localization services to lookup your alternative language version for the user's culture. See this example below which will show a button called "Set string" if the user's culture is "en" (English), but would show "Définir la chaîne" if there culture is "fi" (French).

```html
<button type="submit" class="btn btn-success">
    @(SimpleLocalizer.LocalizeString("Set string", this))
</button>
```

The three parts of this library are:

### `ISimpleLocalizer` - good for simple / short messages

This is aimed at adding messages into ASP.NET Core Views / Pages as shown above (see [CheckNull.cshtml](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Views/StatusGenericLocalizer/CheckNull.cshtml) for an example). 

`ISimpleLocalizer` is simple to use, but has a few limitations such as where the extra languages are stored.

_NOTE: The `SimpleLocalizer` relies on the `LocalizeWithDefault<TResource>` service, which is described next._

### `LocalizeWithDefault<TResource>` service - good in your backend code

This service provides a ways to define the Name (referred to as _localize key_) of the resource file lookup using the name of the class and/or method where your default message is. The code below is taken from the [DefaultLocalizerController](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/DefaultLocalizerController.cs) in this repo.

```c#
public IActionResult StringMessage()
{
    return View((object)
       _localizer.LocalizeStringMessage(          //method that takes a string
        "ExampleMessage".MethodLocalizeKey(this), //localize key is "StringMessage_ExampleMessage"
        "Hello from me!"                          //The message, in the default culture
    ));
}
```

This makes the localize keys easier to understand / find, which is important once to have lots of message to localize. This approach also allows you cut / paste code from one method / class and the localize key will automatically updated.


### `StatusGenericLocalizer` - good for methods that can return errors

This is version of my library called called [`GenericServices.StatusGeneric`](https://github.com/JonPSmith/GenericServices.StatusGeneric) that provides a small, but powerful status handler. The `StatusGenericLocalizer` is provides the same features, but also provide localization of the errors/success messages. See

```c#
public IStatusGeneric StatusGenericWithResult(int year)
{
    var status = new StatusGenericLocalizer<TResource>(_defaultLocalizer);

    //add error and return immediately
    if (year < 0)
        return status.AddErrorString("NumberNegative".ClassMethodLocalizeKey(this, false),
            "The property should not be negative.", nameof(year).CamelToPascal());

    return status; //otherwise it returns with the status.HasErrors property is false
}
```

I needed this to localize my [AuthPermissions.AspNetCore](https://github.com/JonPSmith/AuthPermissions.AspNetCore) but you might find it useful in your application.

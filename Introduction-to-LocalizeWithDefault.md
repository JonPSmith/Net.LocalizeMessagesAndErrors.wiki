A user of the of my library [AuthPermissions.AspNetCore](https://github.com/JonPSmith/AuthPermissions.AspNetCore) (shortened to AuthP) wanted support for multiple languages (known as _localization_) added. I looked at the .NET localization service and here the main issues I had:

1. **Makes your code harder to understand**: The .NET's Localization replaces the message string to represent a message, which makes the code harder to understand, e.g. the error message “When using sharding the the hasOwnDb parameter must not be null.” would become a key something like “ShardingHasOwnDb”.
2. **Makes it harder add localization to an existing app**: Localization isn’t usually added at the start of a project (see MVP - [Minimum Viable Product](https://www.productplan.com/glossary/minimum-viable-product/) approach) so you most likely have code with messages built into your code at to start. .NET's Localization requires to remove the messages in your code and put them in the resource files - that's a lot of work.
3. **Missing localized messages doesn't provide a good user experience**:  If you don't add a localizes message to the resource files, the the .NET localisation shows the key, e.g. “ShardingHasOwnDb”, which isn’t that useful to a user.
4. **Makes a NuGet library hard to use / understand**: Using a NuGet library that uses .NET's Localization would force you to set up the localization and it's resource files, which instantly makes the library hard to setup and understand.

It took me some time to design a library called [Net.LocalizeMessagesAndErrors](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors) that solves issues above (and more). Plus, using the library on my AuthP library (which has hundreds of errors / messages) provides lots feedback on the best design for the library. 

## Example of using LocalizeWithDefault against .NET's Localization

Below are two examples of how localize your application using two approaches, the `ILocalizeWithDefault<TResource>` and .NET's `IStringLocalizer<TResource>` service. Both provide the same result:

- English: `Localized via IStringLocalizer service with culture 'en' on December 8.`
- French: `Localisé via IStringLocalizer le service avec culture 'fr' sur 8 décembre.`

_NOTE: Both approaches have to inject a service but they are identical apart from the type of the service, so I haven't shown that in the example. You can the actual code in [LocalizeWithDefaultController](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/LocalizeWithDefaultController.cs) and [StringLocalizerController](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizedWebApp/Controllers/StringLocalizerController.cs)._

### LocalizeWithDefault example

```c#
public IActionResult Index()
{
    var nameOfService = nameof(IStringLocalizer);
    var cultureName = Thread.CurrentThread.CurrentUICulture.Name;

    return View((object)_localizer.LocalizeFormattedMessage(
        "ExampleMessage".MethodLocalizeKey(this),  //forms the key to the resource file
        "en",                                      //defines the culture below
        //This contains the default string, but also creates the correct key/format for the French version
        $"Localized via {nameOfService} service with culture '{cultureName}' on {DateTime.Now:M}."
    ));
}
```

Using this approach:
- You don't have to set up the resource file for your default culture, but you do need to add the French version into the French resource file. 
- If you forget to add the French version in the resource file, then it will provide the default message (which the user can translate) and also add a log warning that the French version was missing.


### The StringLocalizer example

```c#
public IActionResult Index()
{
    var nameOfService = nameof(IStringLocalizer);
    var cultureName = Thread.CurrentThread.CurrentUICulture.Name;

    return View((object)_localizer["Index_ExampleMessage", //This is key to the resource files 
        nameOfService,  //These three lines provide the dynamic values to go in the localized return
        cultureName,
        DateTime.Now].Value);
}
```

Using this approach:
- You must set up both the English and French versions in the two resource files. 
- If you forget to add the English and/or French versions in the resource file, then it will return the key, in this case "Index_ExampleMessage".
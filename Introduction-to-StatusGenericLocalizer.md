Some years ago, I created a library called [`GenericServices.StatusGeneric`](https://github.com/JonPSmith/GenericServices.StatusGeneric) that provides a small, but powerful status handler. Its main job is to define a standard interface, `IStatusGeneric`, to pass back the status of the a method etc. I have used this small library in many of my applications / libraries, including my library called [AuthPermissions.AspNetCore](https://github.com/JonPSmith/AuthPermissions.AspNetCore) (shortened to AuthP).

A user of the AuthP library wanted support for multiple languages (known as [_localization_](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization#make-the-apps-content-localizable), which means I had to create a version of the `GenericServices.StatusGeneric` that handles localization. This [Net.LocalizeMessagesAndErrors](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors) contains the code that implements the same features needed to support the `IStatusGeneric` /  `IStatusGeneric<TReturn>` interfaces but has extra code to localize any errors or messages that the status   


## Quick look at the basic [`GenericServices.StatusGeneric`](https://github.com/JonPSmith/GenericServices.StatusGeneric)

This library allows you to create a _status_ which you can add / manage errors and also setup a message on it return to show to the user. Here are the key properties in the `IStatusGeneric`

- `IReadOnlyList<ErrorGeneric> Errors`, which starts empty, but there are methods to add a error to this list.
   - Each error uses a .NET `ValidationResult` which can have the name of properties that this applies to. This allows your frontend to show the error(s) next to the property. 
- `string Message`, which can optionally set a success message.
   - If there are errors then your success message is replaced with "Failed with NN errors".
- `bool IsValid`, which is `true` if there aren't any errors.
- `bool HasErrors`, which is `true` if there are any errors.
- There is also a `IStatusGeneric<out T>` version which returns a value:
   - If there are no errors it returns the value set by the `SetResult<T>` method
   - If there are errors, it returns `default<T>`

_NOTE: The `GenericServices.StatusGeneric`'s [Readme file](https://github.com/JonPSmith/GenericServices.StatusGeneric#readme) shows show examples of how you might use this library in your code.

## How does the StatusGenericLocalizer add localization?

To add localization to the AuthP library, then I had to create a new version of the original `GenericServices.StatusGeneric` library, but can localize the `Errors` strings and the `Message`. It hides the localization in the StatusGenericLocalizer code so that it can still return `IStatusGeneric` / `IStatusGeneric<T>` result. That stops me from having to change the code that used the original `IStatusGeneric` / `IStatusGeneric<T>` interfaces.

The StatusGenericLocalizer version does change the methods you use to create the status, add errors and set the success message to return. The code below (taken from [ExamplesOfStatusGenericsLoc](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/ServiceLayer/ExamplesOfStatusGenericsLoc.cs) in this repo) shows the two localized strings: an error message and a returned `Message` containing the summary of what happens.

```c#
public IStatusGeneric CheckNull(string? month)
{
    //The StatusGenericLocalizer constructor takes:
    //<TResource>, which defines part of the resource file's name where the other languages are stored in
    //param1: The culture of the message / errors within this method - in this case, generic English
    //param2: An instance of the ILocalizeWithDefault<TResource> service
    var status = new StatusGenericLocalizer<TResource>("en", _localizeDefault);

    //add error and return immediately
    if (month == null)
        //You can return just an error message, but adding the property name will improve
        //the error feedback in ASP.NET Core etc. (Note the use of the CamelToPascal method)
        return status.AddErrorString("NullParam".JustThisLocalizeKey(this), 
            "The input must not be null.", nameof(month).CamelToPascal());

    //This 
    status.SetMessageString("Success".ClassMethodLocalizeKey(this, false), 
        "Successful completion.");

    //If no errors were added then:
    //- The Message contain the localized message you set.
    //- HasErrors and IsValid properties are false and true respectively
    //If there are errors then:
    //- the Message has the format of "Failed with NN errors", but localized.
    //- HasErrors and IsValid properties are true and false respectively
    return status;
}
```

_NOTE: Look at the [ExamplesOfStatusGenericsLoc](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/ServiceLayer/ExamplesOfStatusGenericsLoc.cs) for more examples of using the StatusGenericLocalizer and the `GenericServices.StatusGeneric`'s [Readme file](https://github.com/JonPSmith/GenericServices.StatusGeneric#readme) for the basics of using this type of status use._ 

The StatusGenericLocalizer relies on the `ILocalizeWithDefault<TResource>` service which must be present. But the `ILocalizeWithDefault<TResource>` may or may not have the `IStringLocalizer<TResource>` service.
- If the `IStringLocalizer<TResource>` service **isn't** registered to the DI, then the default message will be returned and no error log is created. It is assumed that not having a `IStringLocalizer<TResource>` service means you don't (yet) want localization.
- If the `IStringLocalizer<TResource>` service **is** registered to the DI, then it will get the localized string from the resource files. If the resource file, or the entry in the file are missing the default message will be returned and warning will be logged.
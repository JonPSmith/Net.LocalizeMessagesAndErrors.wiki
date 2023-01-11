To look up a localized message you need a string as the key to localized message (in the resource files this lookup string is called  `Name`, but in my code I call it the _localise key_). This localise key should be unique to the localized message. 

The .NET localization service uses string constant, e.g. "HelloMessage", to lookup the localized message in the resource file. But when I started localizing over 100 localized messages in five projects I found using string constant as the localize key was hard work and error prone. My solution was to define a format that has three parts:

- An optional {class} part which uses the `class` or `struct` that the localise key is created in.
- An optional {method} part that uses the `member` (method, set/get, etc) that the localise key is created in.
- A final string that the developer provides.

_NOTE: the code and documentation refer to {class} and {method} because that's where they are usually used in, but as the definition of the {class} and {method} does cover other types and members._

Here is an example of a localise key using all three parts:

```
StringLocalizerController_Index_ExampleMessage
```

This localize key format allows me to build extension methods that automatically provide the {class} and {method} where needed. Also the extension methods can capture extra data that helps with reporting errors and for checking the localize keys are unique, which is covered later.

## List of localize key extension methods

Here is a list of all of the methods and the type of localize key string they create: 

| Extension method | produced localize key | Comment |
| ------ | --------------------- | ------- |
| `ClassMethodLocalizeKey` | `{className}_`<br>`{methodName}_`<br>`{localKey}` | produce a unique key across the whole application |
| `ClassLocalizeKey`       | `{className}_`<br>`{localKey}`  | Useful if you have the same message used in multiple places in the class |
| `MethodLocalizeKey`      | `{methodName}_`<br>`{localKey}` | Useful if you have a Resource file per class | 
| `JustThisLocalizeKey`    | `{localKey}`              | This is useful if you have a message that is the same everywhere within the resource file, or you want to create your own localize key |
| `AlreadyLocalized`       | none | Tells the service that the message has already localized |

The code below is an example of one of these methods, in this example the localize key would be $"{methodname}_ExampleMessage".

```c#
"ExampleMessage".MethodLocalizeKey(this) //The 'this' provides the class where you created the key 
```

There is also duplicate set of the extension methods listed above, but with `Static` on the front of the method name. These are there to use in static methods etc. where you can't provide a `this` value. Instead you can a type of a class, as shown in the code below 

```c#
"ExampleMessage".StaticMethodLocalizeKey(typepf(MyStaticClass))
```

The advantages of using these extension methods are:

- The methods fills in the {class} and {method} parts for you.
- It easier to create a unique localize key.
- Plus these extension methods obtain extra data for finding / checking localize key

But be aware, if you rename a class or method, then the localize key automatically changes, then you need to update the resource files' `Name` to match the new localize key string.


## The balance between readable localize key and being unique.

If you are using the {class} part in your localize keys, then you can either use:

- The `FullName` of the class, which you can be certain it will be unique but long.
- The `Name`, which is much shorter (and readable), but it might not be unique.

For instance in my AuthP library I have a [`AuthRolesAdminService`](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/AuthPermissions/AdminCode/Services/AuthRolesAdminService.cs) class that need localized keys. But if I use the `FullName` of this `AuthRolesAdminService` class, then the {class} part of the localized key would be `AuthPermissions.AspNetCore.AuthPermissions.AdminCode.Services.AuthRolesAdminService`, which is very long. It also makes it harder to differentiate this from the two other services in the `...AdminCode.Services` folder.

I have added two ways to produce unique keys that contain a {class} part which is shorter and easier to read.

### 1. Have the developer confirm that the class has a unique name

I know that the `AuthRolesAdminService` name is unique in my applications (i.e. there are no other classes, structs etc/ in any projects / folders that has the  `AuthRolesAdminService` name). So I have added a parameter called `nameIsUnique` the methods that add a {class} part and if I set that to `true`, then it will use the `Name` of the class, and not the `FullName`. Here is the 

```c#
public class AuthUsersAdminService : IAuthUsersAdminService
{
   private readonly IDefaultLocalizer<LocalizeResources> _localizeDefault;

   //ctor left out

   public string SomeMessage()
   {
      return _localizer.LocalizeStringMessage(
            "ExampleMessage".ClassMethodLocalizeKey(this, true),
            "Hello from me!"));
      //The localise key string would be "AuthRolesAdminService_SomeMessage_ExampleMessage"
   }
```

### 2. Add an attribute to the class to define the {class} part
 
If there is another class / struct than has the name, or you want a better {class} part, then you can add the [`LocalizeSetClassName` attribute](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizeMessagesAndErrors/LocalizeSetClassNameAttribute.cs) as shown below.

```c#
[LocalizeSetClassName("UsersAdmin")]
public class AuthUsersAdminService : IAuthUsersAdminService
{
   //Rest of the class left out
```

The localize key in the [1 Have the developer confirm that the class has a unique name](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Accessing-a-localized-message#1-have-the-developer-confirm-that-the-class-has-a-unique-name) section would now be "UsersAdmin_SomeMessage_ExampleMessage".

## The extra data that the extension methods hold

The extension methods create a [`LocalizeKeyClass`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizeMessagesAndErrors/LocalizeKeyClass.cs) which has extra data on the class, method and line number (via [caller information attributes](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/attributes/caller-information)) of where the extension method was called from. This is used for:

- If a lookup in the resources files fails, then a warning log is created and it contains the class, method and line number to help you find the missing localization.
- If the creating of the message has a `FormatException`, then error log is created and it contains the class, method and line number to help you find the missing localization.
- By replacing the `IDefaultLocalizer` with a stub version in your tests, then you can obtain information on the localize key, message and where the extension method is called. I have a stub version that (optionally) writes all this information into a database, and also detects localize keys that have different message formats - see ??? [???].

## Conclusion - the benefits of using extension methods to create the localize key

I found out the hard way on adding localization to my very big [AuthPermissions.AspNetCore](https://github.com/JonPSmith/AuthPermissions.AspNetCore) library that using strings for the localize key was hard work and it was easy to create a non-unique localize key when I cut / paste code. And as I built this localization library I found other extra features that helped with debugging. Here is a list of benefits I have found.

- It provides an easier and clearer way to create a unique Localize Key as the extension methods can automatically provide the class and method part of the Localize Key.
- When the localized message is missing, or if the create of the localized message fails, then its logged with extra class, method, and line number of where the localization method is called also added. That helps finding and fixing problems. 
- In your tests (and potentially in your application) you can log every `DefaultLocalizer` localization and use this to:
    - Check that you have provided entries in the correct resource files.
    - Detect localize keys that have different message formats
    - Visually checking the logged localize key and Message to check that localization is correct. I have found a few mistakes this way.



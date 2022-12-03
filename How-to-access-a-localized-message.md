The .NET localization code uses a combination of three things:

- A class, referred by the name `TResource`, who's `FullName` defines the first part of a resource file that holds the localized messages in a `Name` / `Value` dictionary-type lookup.
- The culture of the language, e.g. `en-US`, is the last part of the filename, with the resource files ending with the `.resx`.
- A string, referred to as _localize key_, which provides the `Name` to find the `Value`.

### How to organize your resource files

In simple applications you might a localization resource file per ASP.NET Core controller, but once your application becomes bigger, say with different layers etc., you need to think how you should organize your resource files. The two extremes are listed below with their pros and cons:

- One resource file per class:
   - Pros: Your localize keys only have to be unique within the class.
   - Cons:  You need to create lots of localization resource files.
- One resource file per application: 
   - Pros: One (big) localization resource file
   - Cons: Your localize keys have to be unique across the whole application.

The `LocalizeWithDefault<TResource>` service supports either approaches because it uses extension methods (see next section) that makes is just as easy to create a unique localize keys at the method, class or both. 

### Creating localize keys via extension methods

 code uses a string (which I refer to as _localize key_) for the lookup of messages in the resource files. But when I build (and used!) the LocalizeWithDefault service I found that using extension methods to define the localize key 
had lots of advantages, which is explained at the end [???]. 

### The basics of finding a localization message in the 

To start here is a example of using the `ClassMethodLocalizeKey` extension method when using LocalizeWithDefault service methods.

```c#
public IActionResult StringMessage()
{
    return View((object)_localizer.LocalizeStringMessage(
        "ExampleMessage".ClassMethodLocalizeKey(this),
        "en",
        "Hello from me!"
    ));
}
```

Here is a list of all of the methods and the type of localize key string they create: _NOTE: the `{localKey}` part is the string you provide to the extension method and is assumed to be unique within a class or method._

| Extension method | produced localize key | Comment |
| ------ | --------------------- | ------- |
| `ClassMethodLocalizeKey` | `{className}_{methodName}_{localKey}` | produce a unique key across the whole application |
| `MethodLocalizeKey`      | `{methodName}_{localKey}` | Useful if you have a Resource file per class | 
| `ClassLocalizeKey`       | `{className}_{localKey}` | Useful if you have a message used in multiple places in the class |
| 


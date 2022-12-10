If you are unit testing an application that uses `LocalizeWithDefault<TResource>` service, then is a very replacement class that returns the default messages. This is easier than building a tests that the .NET localization `IStringLocalizer<TResource>` service (but I still cover this at the end of this document). 

_NOTE: Most of the time you don't care about testing the localization code because someone else has already checked that code, but sometimes you might want to check the resource files have the correct name / value in them. I don't cover that in this document._  

Here are the two approaches for unit testing  application that uses LocalizeWithDefault:

- Use the [`StubLocalizeWithDefault`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizeMessagesAndErrors/UnitTestingCode/StubLocalizeWithDefault.cs) class, which is simple and quick.
- Use the [`StubLocalizeDefaultWithLogging`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/Test/StubClasses/StubLocalizeDefaultWithLogging.cs) class which logs all the localized messages created during your unit tests to a SQL Server database. Useful for getting the name / format of the messages you have to put in the resource files.

## Using the `StubLocalizeWithDefault` class

The code below, based on from the [`TestExamplesOfStatusGenericsLoc`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/Test/UnitTests/TestExamplesOfStatusGenericsLoc.cs) class, which simply return the default messages.

```c#
[Fact]
public void TestCheckNull_Success()
{
    //SETUP
    var stubDefaultLoc = new StubLocalizeWithDefault<HomeController>();
    Thread.CurrentThread.CurrentUICulture = new CultureInfo("en-GB");

    var service = new ExamplesOfStatusGenericsLoc<HomeController>(stubDefaultLoc);

    //ATTEMPT
    var status = service.CheckNull("123");

    //VERIFY
    status.Message.ShouldEqual("Successful completion.");
}
```

The [`StubLocalizeWithDefault`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizeMessagesAndErrors/UnitTestingCode/StubLocalizeWithDefault.cs) just returns the default messages in your code. The class is only has about 10 lines of code so its simple and fast and part of the [Net.LocalizeMessagesAndErrors](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors) library.

## Using the `StubLocalizeDefaultWithLogging` class

This works exactly as the `StubLocalizeWithDefault` i.e it returns the default message, but at the same time it can write the full detail of the localized message, plus the places in your code where the message / localization key was created. The only downside is it will make the unit tests a little slower. Here is the truncated example of the logs (the full list of what is in the log can be found in the [LocalizedLog](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizeMessagesAndErrors/LocalizedLog.cs) class)

![ExampleLoggingLog](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/Images/ExampleLoggingLog.png) 


This provides you with:

- The list of the Res


 
It also runs a check which sets the `SameKeyButDiffFormat` to true if it finds an existing entry with the same ResourceFile / LocalizeKey, but a different different message format. 


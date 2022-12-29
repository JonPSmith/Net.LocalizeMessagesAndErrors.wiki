This document defines different ways to unit test an application which uses the `ISimpleLocalizer` or `IDefaultLocalizer` services to localize the languages in the application. 

The approaches in this document mainly _stubbing out_ the localization services (see [Use stubs to isolate parts of your application from each other for unit testing](https://learn.microsoft.com/en-us/visualstudio/test/using-stubs-to-isolate-parts-of-your-application-from-each-other-for-unit-testing) about stubbing) such that the default message is returned. This allows you to use the default messages in your tests without setting any resource files, which makes testing much easier.

## How to test code using the `ISimpleLocalizer` service

This library contains `ISimpleLocalizer` stub called [`StubSimpleLocalizer`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizeMessagesAndErrors/UnitTestingCode/StubSimpleLocalizer.cs) which returns the default message, plus gives you access to the localize key. The code below shows you how you can use the `StubSimpleLocalizer` in your tests - in this case it gets the default message and the localize key.

```c#
[Fact]
public void YourTest()
{
    //SETUP
    var simpleLoc = new StubSimpleLocalizer();

    //ATTEMPT
    var message = simpleLoc.LocalizeString("My message", this);

    //VERIFY
    message.ShouldEqual("My message");
    simpleLoc.LastKeyData.LocalizeKey.ShouldEqual("SimpleLocalizer(My message)");
}
``` 

## How to test code using the `IDefaultLocalizer` service

You have two ways to provide a stub for the `IDefaultLocalizer` service. One is a basic stub class called [`StubDefaultLocalizer`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizeMessagesAndErrors/UnitTestingCode/StubDefaultLocalizer.cs) and a more sophisticated stub called [`StubLocalizeDefaultWithLogging`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/Test/StubClasses/StubLocalizeDefaultWithLogging.Generic.cs) which can log detailed information on every message to a database. 


### Using `StubDefaultLocalizer` stub

The code below, based on from the [`TestLocalizeStringMessage`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/Test/UnitTests/TestLocalizeStringMessage.cs) test class, which returns the default messages and also gives you access to the localize key.

```c#
[Fact]
public void TestStubDefaultLocalizer()
{
    //SETUP
    var defaultLoc = new StubDefaultLocalizer();

    //ATTEMPT
    var message = defaultLoc.LocalizeStringMessage(
        "MyLocalizeKey".MethodLocalizeKey(this),
        "My message");

    //VERIFY
    message.ShouldEqual("My message");
    defaultLoc.LastKeyData.LocalizeKey.ShouldEqual(
        "TestStubDefaultLocalizer_MyLocalizeKey");
}
```

## Using the `StubLocalizeDefaultWithLogging` class

The the [`StubLocalizeDefaultWithLogging`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/Test/StubClasses/StubLocalizeDefaultWithLogging.cs) returns the default message, but logs the full information of the localization event. There are two forms of logging:

- A list of every localization event during the instance of the stub exixts


at the same time it can write the full details of the localized message, plus the places in your code where the message / localization key was created. The only downside is it will make the unit tests a little slower. Here is the truncated example of the logs (the full list of what is in the log can be found in the [LocalizedLog](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizeMessagesAndErrors/LocalizedLog.cs) class)

![ExampleLoggingLog](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/Images/ExampleLoggingLog.png) 


This provides you with:

- The list of the Res


 
It also runs a check which sets the `SameKeyButDiffFormat` to true if it finds an existing entry with the same ResourceFile / LocalizeKey, but a different different message format. 


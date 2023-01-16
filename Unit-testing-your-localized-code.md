This document defines different ways to unit test an application which uses the `ISimpleLocalizer` or `IDefaultLocalizer` services to localize the languages in the application. 

The approaches in this document mainly _stubbing out_ the localization services (see [this Microsoft document](https://learn.microsoft.com/en-us/visualstudio/test/using-stubs-to-isolate-parts-of-your-application-from-each-other-for-unit-testing) about stubbing) such that the default message is returned. This allows you to use the default messages in your tests without setting any resource files, which makes testing much easier. Here is a list of the various types and approaches:

- [How to test code using the `ISimpleLocalizer` service](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Unit-testing-your-localized-code#how-to-test-code-using-the-isimplelocalizer-service)
- [How to test code using the `IDefaultLocalizer` service](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Unit-testing-your-localized-code#how-to-test-code-using-the-idefaultlocalizer-service)
   - [a. StubLocalizeDefaultWithLogging list of logs](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Unit-testing-your-localized-code#a-stublocalizedefaultwithlogging-list-of-logs)
   - [b. StubLocalizeDefaultWithLogging log to database](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Unit-testing-your-localized-code#b-stublocalizedefaultwithlogging-log-to-database)
       - [b1. Setting up the database logging](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Unit-testing-your-localized-code#b1-setting-up-the-database-logging)
       - [b2. Reading the logs in the database](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Unit-testing-your-localized-code#b2-reading-the-logs-in-the-database)
       - [b3. Built-in read and wipe methods](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/wiki/Unit-testing-your-localized-code#b3-built-in-read-and-wipe-methods)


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
    simpleLoc.LastKeyData.LocalizeKey.ShouldEqual(
       "SimpleLocalizer(My message)");
}
``` 

_NOTE: The stub contains a `LastKeyData parameter` that will hold the localize key data. This is useful if you want to check localize keys etc._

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

_NOTE: The stub contains a `LastKeyData parameter` that will hold the localize key data. This is useful if you want to check localize keys etc._

## Using the `StubLocalizeDefaultWithLogging` class

The [`StubLocalizeDefaultWithLogging`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/Test/StubClasses/StubLocalizeDefaultWithLogging.cs) returns the default message, but (optionally) logs the full information of the localization data to a database. This provides a quick way to look at the localized messages, and it can find certain problems.

For each use of a DefaultLocalizer / SimpleLocalizer it shows the localize key, culture, the message and where the localised entry was created (the full list of what is in the log can be found in the [LocalizedLog](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/LocalizeMessagesAndErrors/LocalizedLog.cs) class, which has 9 parameters). 

There are two forms of logging:

- A list of every localization event during the instance of the stub exists. This is useful for adding extra tests on the localize key data.
- Optionally (off by default) it can log the full localization information to a database. Depending how well your test coverage is, this can provide a detailed list of localize keys / messages which is useful when building your resource files. 

**NOTE**: The `StubLocalizeDefaultWithLogging` isn't in the NuGet library because I didn't want the library to contain EF Core code. You need to copy the [`StubLocalizeDefaultWithLogging`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/Test/StubClasses/StubLocalizeDefaultWithLogging.cs) into your test project and add the [EfCore.TestSupport](https://www.nuget.org/packages/EfCore.TestSupport) NuGet packages.

### a. `StubLocalizeDefaultWithLogging` list of logs

The code below shows how to get the log of all the localized messages in a test via the stub's `List<LocalizedLog> Logs` parameter.

```c#
[Fact]
public void TestStubLocalizeDefaultWithLogging_Logs()
{
    //SETUP
    var stubLocalizer = new StubDefaultLocalizerWithLogging
        ("en", GetType());

    //ATTEMPT
    stubLocalizer.LocalizeStringMessage(
        "Test1".MethodLocalizeKey(this),
        "Hello Earth");

    //VERIFY
    stubLocalizer.Logs.Count.ShouldEqual(1);
    stubLocalizer.Logs[0].ActualMessage.ShouldEqual("Hello Earth");
    stubLocalizer.Logs[0].LocalizeKey.ShouldEqual(
        "TestStubLocalizeDefaultWithLogging_Logs_Test1");
}
```

### b. `StubLocalizeDefaultWithLogging` log to database

I find logging the detailed list of localize keys / messages when running my unit tests is very useful because it gives me the information for setting up the resource files containing the extra languages. The only downside is it will make the unit tests slower - in this library it takes ~1.5 seconds without logging to the database, but ~2 seconds with logging to the database. Thankfully you can turn the database logging on or off by setting the `SaveLocalizesToDb` to true or false respectively - see next section. 

#### b1. Setting up the database logging

You need to add a appsettings.json to your test project which a) provides the connection string of the database to log to, and b) the "SaveLocalizesToDb" must be true - see example below

```json
{
  "ConnectionStrings": {
    "LocalizationCaptureDb": "connection string to your database to log to"
  },

  "SaveLocalizesToDb": true
}
```

#### b2. Reading the logs in the database

There are various ways to look at the logs, including some code in the `StubLocalizeDefaultWithLogging`, but I mainly read the data via LINQPad or Azure Data Studio. The screenshot shows part of the localization via LINQPad.

![ExampleLoggingLog](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/Images/ExampleLoggingLog.png) 

_NOTE the PossibleErrors column, which will detect an existing entry with the same localise key, but the message has a different message / format._

### b3. Built-in read and wipe methods

Inside the `StubLocalizeDefaultWithLogging` class there are two methods:

- `ListLocalizationCaptureDb`, which will return all the entries in the database as a list of `LocalizedLog`s.
- `WipeLocalizationCaptureDb`, which wipes all the entries from the database. If you want to get an overview of the localize data its best to wipe the database and then run all your unit tests. This will ensure you are looking at the latest localization state. 

You don't need these methods as you can do the same with any database access code, but if you want to use these then have a look at the [`LocalizationCaptureCommands`](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors/blob/main/Test/UnitCommands/LocalizationCaptureCommands.cs). Because I don't these tests to run normally I:

1. I add the `[RunnableInDebugOnly]` attribute from my [EfCore.TestSupport](https://github.com/JonPSmith/EfCore.TestSupport) library to these methods which tells xUnit to only run this method unless the test is in Debug mode.
2. I put my normal tests in a top-level folder called `UnitTests` and any manually run tests (I called them _unit commands_) in a top-level folder called `UnitCommands`. That way I can make sure I don't run the unit commands.

_NOTE: If you aren't using my EfCore.TestSupport library then copy the code from [Jimmy Bogard's article](https://lostechies.com//2013/06/20/run-tests-explicitly-in-xunit-net/) that I got it from._



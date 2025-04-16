# Setting the configuration

In case the default configuration (as mentioned in the [documentation](https://github.com/TheBloodyAmateur/EventManager/wiki/Configuration-options#configuration-specification)) does not suffice a use case it can be changed. Either by setting it within the application, or by a json file. In this example we set a couple of different settings to suit our demands like a different time- and event format, but also a different file path for the logs:

```json
{
  "event": {
    "timeFormat": "dd.MM.yyyy",
    "eventFormat": "json"
  },
  "logFile": {
    "filePath": "/var/log/myApplication/"
  }
}
```

# Initialising the EventManager

In case the configuration was set up with a config file an object can be created by simply passing the path of the configuration to the constructor:

```java
EventManager eventManager = new EventManager("/etc/myApplication/loggingConfig.json");
```

If the settings need to be set or changed within the application:

```java
LogHandler logHandler = new LogHandler("",true);
logHandler.getConfig().getEvent().setEventFormat("json");
EventManager eventManager = new EventManager(logHandler);
```
In this code snippet a LogHandler object is generated with an empty String, as we do not use a configuration file, and true to activate the print out option. The object can be utilised to set the event format to json. After the custom settings wer set the EventManager object can be utilised.

# Using the EventManager

With the EventManager object we can create our logs:

```java
eventManager.logErrorMessage("Application can't reach the database");
eventManager.logWarningMessage("Application is running out of memory");
eventManager.logFatalMessage("Application is shutting down");
```

In case that simple messages do not suffice we can create key-value pairs of messages with the `KeyValueWrapper` class:

```java
eventManager.logWarningMessage(new KeyValueWrapper("user",srcUser), new KeyValueWrapper("action","login"));
```

# Ending EventManager 

As the EventManager is a multithreaded library the threads need to be closed properly when the application is shutdown, this can be achieved by calling the "stopPipeline" method:

```java
EventManager eventManager = new EventManager("");
eventManager.logFatalMessage("Application is shutting down");
eventManager.stopPipeline();
```
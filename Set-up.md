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
public void example(){
    EventManager eventManager = new EventManager("/etc/myApplication/loggingConfig.json");
}
```

If the settings need to be set or changed within the application:

```java
public void example(){
    LogHandler logHandler = new LogHandler(new ConfigLoader(""));
    logHandler.getConfig().getEvent().setEventFormat("json");
    logHandler.getConfig().getEvent().setPrintToConsole(true);
    EventManager eventManager = new EventManager(logHandler);
}
```
In this example the an object from the LogHandler class (which is responsible for managing the log files) is created with an empty string as an argument passed to the ConfigLoader class, as we are not utilising any config files. With it the configuration can be set dynamically in the source code.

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
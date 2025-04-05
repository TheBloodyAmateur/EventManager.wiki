# Configuration specification
Here is an example on how a configuration file may look like:

```json
{
  "event": {
    "debuggingMode": false,
    "informationalMode": false,
    "timeFormat": "dd.MM.yyyy h:mm:ss.SSS a z",
    "eventFormat": "kv"
  },
  "logFile": {
    "filePath": "/tmp/",
    "fileName": "application",
    "fileExtension": ".log"
  },
  "logRotateConfig": {
    "maxSizeInKB": 131072,
    "rotationPeriodInSeconds": 10,
    "compressionFormat": "gzip"
  },
  "internalEvents": {
    "filePath": "/tmp/",
    "fileName": "internal",
    "fileExtension": ".log",
    "enabled": "true"
  },
  "processors": [
    {
      "name": "MaskIPV4Address",
      "parameters": {
        "excludeRanges": ["192.168.1.0/24", "10.0.0.0/8"]
      }
    },
    {
      "name": "MaskPasswords",
      "parameters": {}
    }
  ],
  "outputs": [
    {
      "name": "PrintOutput",
      "parameters": {}
    }
  ]
}
```

* The **event** object defines settings about the events themselves

  * **debuggingMode**: Enable or disable the debugging mode and therefore save the debug events (Default: false)

  * **informationalMode**: Enable or disable the informational mode and therefore save the info events (Default: false)

  * **printAndSaveToFile**: An option to both save the events in a file, but also print them out in the console (Default: false)

  * **printToConsole**: If enabled only prints the events in the console and doesn't write them to a log file (Default: false)

  * **timeFormat**: The time format specified for the events. Note that it has to be a valid time format as specified in the documentation of the [DateTimeFormatter class](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html). In case the format is not valid the EventManager will fall back to its default format.  (Default: "dd.MM.yyyy h:mm:ss.SSS a z")

  * **eventFormat**: Specifies the format of the events. Some of the options include csv, xml, json, kv (Key-Value) or the default format of the EventManager (Default: default).

<hr>

* The **logFile** object defines basic settings for the log file:

  * **filePath**: The file path of the log file (Default: "/tmp/")

  * **fileName**: The name of the log file (Default: "application")

  * **fileExtension**: The file extension of the log file (Default: ".log")

<hr>

* The **logRotateConfig** specifies the configuration about the log rotation:

  * **maxSizeInKB**: The maximum size a log file can be in KB before it gets rotated (Default: 131072)

  * **rotationPeriodInSeconds**: The period after which a file should be rotated in seconds (Default: 10)

  * **compressionFormat**: The compression format with which the log files should be compromised (Default: gzip)

<hr>

* **internalEvents** specifies configuration about the EventManagers own internal events:

  * **filePath**: The file path of the log file (Default: "/tmp/")

  * **fileName**: The name of the log file (Default: "internal")

  * **fileExtension**: The file extension of the log file (Default: ".log")

  * **enabled**: Whether to enable the internal logs or not (Default: true)

<hr>

**processors** specifies a list of Processors which apply transformations or enrichments on the events:

Each objects represents a Processor, specified by the name of the processor(class) and possible parameters specific to the class. Default Processor is the MaskPasswords processor.

<hr>

**outputs** specifies a list of Outputs which send events to a dedicated destination:
Each objects represents an Output, specified by the name of the output(class) and possible parameters specific to the class. Default Output is the LogOutput output.

# Partial configuration
In case not all configuration needs to be set the json file can be set accordingly. E.g.: All default configuration suit the current use case except the logFile settings. Then only this part of the json needs to be specified:

```json
{
  "logFile": {
    "filePath": "/var/log/myApplication/",
    "fileName": "myApplication",
    "fileExtension": ".differentExtension"
  }
}
```

The EventManager (or to be precise, the underlying ConfigLoader class) will load the configuration and replace the missing settings with the default values.

# Set configuration during runtime

It is possible to set and update the configuration during runtime of the application. In this example you can set the **eventFormat** attribute to default:

```java
public void example(){
    LogHandler logHandler = new LogHandler(new ConfigLoader("/etc/myApplication/loggingConfig.json"));
    logHandler.getConfig().getEvent().setEventFormat("default");
    EventManager eventManager = new EventManager(logHandler);
}
```

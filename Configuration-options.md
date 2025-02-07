Here is an example on how a configuration file may look like:

```yaml
{
  "event": {
    "debuggingMode": false,
    "informationalMode": false,
    "printAndSaveToFile": false,
    "printToConsole": false,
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
  }
}
```

* The **event** object defines settings about the events themselves
  * **debuggingMode**: Enable or disable the debugging mode and therefore save the debug events (Default: false)

  * **informationalMode**: Enable or disable the informational mode and therefore save the info events (Default: false)

  * **printAndSaveToFile**: An option to both save the events in a file, but also print them out in the console (Default: false)

  * **printToConsole**: If enabled only prints the events in the console and doesn't write them to a log file (Default: false)

  * **timeFormat**: The time format specified for the events. Note that it has to be a valid time format as specified in the documentation of the [DateTimeFormatter class](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html). In case the format is not valid the EventManager will fall back to its default format.  (Default: "dd.MM.yyyy h:mm:ss.SSS a z")

  * **eventFormat**: Specifies the format of the events. Some of the options include csv, xml, json, kv (Key-Value) or the default format of the EventManager (Default: default).
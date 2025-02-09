# Configuration
The log rotation can be configured using the following section of the configuration file:

```json
"logRotateConfig": {
  "maxSizeInKB": 131072,
  "rotationPeriodInSeconds": 10,
  "compressionFormat": "gzip"
}
```

* maxSizeInKB**: The maximum size a log file can be in KB before it gets rotated (Default: 131072)

* *rotationPeriodInSeconds**: The period after which a file should be rotated in seconds (Default: 10)

* *compressionFormat**: The compression format with which the log files should be compromised (Default: gzip)

***


For further information about the general configuration look up the [documentation](https://github.com/TheBloodyAmateur/EventManager/wiki/Configuration-options#configuration-specification). 

The EventManager offers the possibility to compress the files in either GZIP or ZIP format. More formats may come in the future. To check whether any of the log files need to be rotated/compressed the instance method <checkIfLogFileNeedsRotation> of the LogHandler class can be called:

```java
public void example(){
    LogHandler logHandler = new LogHandler(new ConfigLoader("/etc/myApplication/loggingConfig.json"));
    logHandler.checkIfLogFileNeedsRotation();
}
```


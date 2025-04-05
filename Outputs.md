# Introduction
Outputs are destinations to which events are sent to. After events have been computed by the Processors they are passed to a list of Outputs which essentially is the destination to which the events are sent.

# List of Outputs
For the time being there are three Output destinations a event can be sent to:#

* **PrintOutput**: Printed out to the console.
* **LogOutput**: Written to a log file.
* **SocketOutput**: Sent to a socket.

# Usage
To add a new Output to the pipeline the OutputEntry class can be utilised. In this example we add a socket destination by creating a OutputEntry instance and setting the properties for the SocketOutput:
```java
LogHandler logHandler = new LogHandler();
OutputEntry outputEntry = new OutputEntry();
outputEntry.setName("PrintOutput");
logHandler.getConfig().getOutputs().add(outputEntry);
```

Instances of the OutputEntry class can also be added after the EventManager was initialised:

```java
OutputEntry outputEntry = new OutputEntry();
outputEntry.setName("SocketOutput");
outputEntry.setParameters(Map.of("socketSettings",
        List.of(
                new SocketEntry("localhost", 6000)
        )
));
eventManager.addOutput(outputEntry);
```

# Remove and add Outputs
The EventManager offers methods for both removing Outputs from the pipeline, but also adding them.

## Adding Outputs
To add a Output to the pipeline the addOutput method can be used:
```java
LogHandler logHandler = new LogHandler(configPath, true);
OutputEntry outputEntry = new OutputEntry();
outputEntry.setName("PrintOutput");
logHandler.getConfig().getOutputs().add(outputEntry);
```

## Removing Outputs
There are two methods to remove Outputs, either by the name of the class:
```java
eventManager.removeOutput("PrintOutput");
```

...or by stating the instance with which the Output was added in the first place:
```java
OutputEntry outputEntry = new OutputEntry();
outputEntry.setName("PrintOutput");
logHandler.getConfig().getOutputs().add(outputEntry);

EventManager eventManager = new EventManager(logHandler);

eventManager.removeOutput(outputEntry);
```
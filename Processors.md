# Introduction
Processors are operations which transform or enrich events. When events are logged they are first passed into the processing queue which applies the processors on the events before passing them into the event queue which writes the events to the log file. The default processor is the MaskPassword processor, which masks passwords (in case they were logged (un)willingly).

# List of processors

There are different type of processors implemented:

* **MaskPasswords**: Masks passwords
* **EnrichingProcessor**: Enriches events with additional metadata (IP address of the current machine, hostname, thread name and thread ID, username, java version and many more)
* **FilterProcessor**: Filters out events that contain a either one or multiple terms
* **RegexProcessor**: Matches and replaces terms
* **SampleProcessor**: Only passes the n-th event to the next stage in the pipeline

# Usage
To add a new Processor to the pipeline the ProcessorEntry class can be utilised. In this example we add a RegexProcessor which replaces events which have the ERROR level with the meaningful KETCHUP:

```java
EventManager eventManager = new EventManager(logHandler);

ProcessorEntry processorEntry = new ProcessorEntry();
processorEntry.setName("RegexProcessor");
processorEntry.setParameters(Map.of("regexEntries",
List.of(
           new RegexEntry("level","ERROR", "KETCHUP")
        )
));

eventManager.addProcessor(processorEntry);
```

They can also be added to the LogHandler, before the EventManager instance is initialised:

```java
LogHandler logHandler = new LogHandler("/config/path.json", true);
logHandler.getConfig().getEvent().setEventFormat("json");

OutputEntry outputEntry = new OutputEntry();
outputEntry.setName("PrintOutput");
logHandler.getConfig().getOutputs().add(outputEntry);

ProcessorEntry processorEntry = new ProcessorEntry();
processorEntry.setName("FilterProcessor");
processorEntry.setParameters(Map.of("termToFilter", List.of("test")));

logHandler.getConfig().getProcessors().add(processorEntry);
```

# Remove and add Processors
The EventManager offers methods for both removing processors from the pipeline, but also adding them.

## Adding processors
```java
ProcessorEntry processorEntry = new ProcessorEntry();
processorEntry.setName("RegexProcessor");
processorEntry.setParameters(Map.of("regexEntries",
        List.of(
                new RegexEntry("level","ERROR", "KETCHUP")
        )
));

eventManager.addProcessor(processorEntry);
eventManager.removeProcessor("RegexProcessor");
```

## Removing processors
The removal of processors can be achieved from two different methods:

Either by deleting the processor by its name:
```java
eventManager.removeProcessor("RegexProcessor");
```

...or by passing the processor object which was used to initialise it in the first place:
```java
eventManager.removeProcessor(procecesorEntry);
```
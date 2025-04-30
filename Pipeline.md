The EventManager and InternalEventManager process their events by using the following pipeline: 

![Pipeline visualisation](https://eventmanagerpython.readthedocs.io/en/latest/_images/pipeline.png)

The events are passed to the Processing thread. Each thread is processed and/or enriched with the specified Processors (RegexProcessor, SampleProcessor, ...). From there the events are ingested into the Event thread which directs each event to the specified Output, may it be a log file, console, socket, all three or specific ones.

Due to the fact that the pipeline consists of threads the EventManager must be stopped gracefully to ensure proper closer of the threads. This can be achieved by calling the stopPipeline method:

```java
EventManager eventManager = new EventManager("/path/to/config/file.json");
eventManager.logWarningMessage("Shine bright like a diamond!);
eventManager.stopPipeline();
```
# Description
Even though the EventManager provides efficient and meaningful events, there are use cases which require different information or format of events. For this case the EventCreator was created, a class with which events can be created within the code itself. It offers maximum flexibility when creating events, by not forcing specific fields on the event and letting developers choose their own event types.   

# Methods
Some options offered by the EventCreator

* **EventCreator(String format)**: The constructor of the EventCreator. The provided format can be json, xml, csv. If nothing is specified or the value is invalid the default format is specified, similar to the default log format.
* **lineNumber()**: Append the line number
* **timestamp(String timestampFormat## )**: Append the timestamp. If the provided timestamp format is not valid it faults back to _"dd.MM.yyyy h:mm:ss.SSS a z"_

More methods can be found under the [documentation](https://thebloodyamateur.github.io/EventManager/)

# Examples
```java
import com.github.eventmanager.formatters.EventCreator;

public class Main {
    public static void main(String[] args) {
        String eventCreator = new EventCreator("json").lineNumber().className().create();
        System.out.println(eventCreator);
    }
}
```

```bash
{"lineNumber": "5","methodName": "main"}
```
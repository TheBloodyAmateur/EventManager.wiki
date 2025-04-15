# Introduction
The monitoring method provides a way with which operations can be passed, executed and logged on. Some applications or specific parts (e.g. SQL queries or network requests) take a up a lot of time and it is worth to monitor their execution time. The monitoring option of the EventManager offers said feature, this example showcases how to monitor the execution of a SQL query on a SQLite database:

```java
var url = "jdbc:sqlite:my.db";
var sql = "CREATE TABLE IF NOT EXISTS warehouses (" +
  "	id INTEGER PRIMARY KEY," +
  "	name text NOT NULL," +
  "	capacity REAL" +
  ");";
var conn = DriverManager.getConnection(url);
var stmt = conn.createStatement()

EventManager eventManager = new EventManager(logHandler);

eventManager.monitor("tableCreation", Duration.ofMillis(100), () -> {
    stmt.execute(sql);
});
```

The method takes three arguments:
* The operation name with which the operation should be logged, in case it passes it threshold.
* The Threshold after which the operation should be logged, as a Duration object
* The Runnable object, containing the operation itself.

In case the operation surpasses the specified threshold a events is logged, similar to this example

```
[15.04.2025 8:00:39.065 pm CEST] ERROR com.github.eventmanager.EventManager monitor 323: Operation tableCreation took 1004 ms
```
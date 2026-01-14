# logger/backend/HytaleFileHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/logger/backend/HytaleFileHandler.java`

## Types

### class `HytaleFileHandler`

```java
public class HytaleFileHandler extends Thread
```

#### Fields

- `FileHandler fileHandler`  
  _private_
- `String fileName`
- `String fileNamePart`
- `HytaleFileHandler INSTANCE`  
  _final_
- `DateTimeFormatter LOG_FILE_DATE_FORMAT`  
  _final_
- `BlockingQueue<LogRecord> logRecords`  
  _final_
- `Path logsDirectory`
- `ObjectArrayList objectArrayList`

#### Methods / Constructors

- **ctor** `add(logRecord)`
- **ctor** `catch(InterruptedException ignored)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(InterruptedException ignored)`
- **ctor** `close()`
- **method** `void enable()`  
  _public_
- **method** `new FileHandler(fileName)`
- **ctor** `flush()`
- **ctor** `for(; !isInterrupted()`
- **ctor** `forEach(this.fileHandler::publish)`
- **ctor** `get("logs/", new String[0])`
- **method** `FileHandler getFileHandler()`  
  _public_
- **method** `new HytaleFileHandler()`
- **method** `public HytaleFileHandler()`
- **ctor** `if(this.fileHandler != null)`
- **method** `new IllegalStateException("Thread should not be started when no file handler exists!")`
- **method** `new IllegalStateException("Already enabled!")`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `join()`
- **method** `void log(@Nonnull LogRecord logRecord)`  
  _public_
- **method** `new ObjectArrayList()`
- **ctor** `ofPattern("yyyy-MM-dd_HH-mm-ss")`
- **ctor** `publish(logRecord)`
- **ctor** `requireNonNull(this.fileHandler)`
- **method** `void run()`  
  _public_
- **method** `new RuntimeException("Failed to create file handler!", e)`
- **ctor** `setDaemon(true)`
- **ctor** `setEncoding("UTF-8")`
- **ctor** `setLevel(Level.ALL)`
- **method** `void shutdown()`  
  _public_
- **ctor** `start()`
- **ctor** `super("HytaleLogger")`

### Record `logRecord`

```java
Record logRecord
```

#### Methods / Constructors

- **ctor** `add(logRecord)`
- **ctor** `publish(logRecord)`


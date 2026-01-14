# logger/backend/HytaleConsole.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/logger/backend/HytaleConsole.java`

## Types

### class `HytaleConsole`

```java
public class HytaleConsole extends Thread /* */
```

#### Fields

- `HytaleLogFormatter formatter`  
  _final_
- `HytaleConsole INSTANCE`  
  _final_
- `BlockingQueue<LogRecord> logRecords`  
  _final_
- `String msg`
- `ObjectArrayList objectArrayList`
- `OutputStreamWriter serrwriter`  
  _private_
- `OutputStreamWriter soutwriter`  
  _private_
- `String terminalType`  
  _private_
- `String TYPE_DUMB`  
  _final_

#### Methods / Constructors

- **ctor** `catch(InterruptedException ignored)`
- **ctor** `catch(InterruptedException ignored)`
- **ctor** `catch(Exception exception)`
- **ctor** `catch(Exception exception)`
- **ctor** `catch(Exception ex)`
- **ctor** `catch(Exception exception)`
- **ctor** `catch(Exception exception)`
- **ctor** `catch(Exception exception)`
- **ctor** `equals(this.terminalType)`
- **ctor** `flush()`
- **ctor** `flush()`
- **ctor** `flush()`
- **ctor** `flush()`
- **ctor** `for(; !isInterrupted()`
- **ctor** `forEach(this::publish0)`
- **ctor** `format(record)`
- **method** `HytaleLogFormatter getFormatter()`  
  _public_
- **method** `new HytaleConsole()`
- **method** `private HytaleConsole()`
- **method** `new HytaleLogFormatter(this::shouldPrintAnsi)`
- **ctor** `if(this.soutwriter != null)`
- **ctor** `if(this.serrwriter != null)`
- **ctor** `if(this.serrwriter != null)`
- **ctor** `if(this.serrwriter != null)`
- **method** `else if(this.soutwriter != null)`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `join()`
- **method** `new ObjectArrayList()`
- **ctor** `offer(logRecord)`
- **method** `new OutputStreamWriter(HytaleLoggerBackend.REAL_SOUT, StandardCharsets.UTF_8)`
- **method** `new OutputStreamWriter(HytaleLoggerBackend.REAL_SERR, StandardCharsets.UTF_8)`
- **ctor** `print(msg)`
- **ctor** `print(msg)`
- **ctor** `printStackTrace(System.err)`
- **method** `void publish(@Nonnull LogRecord logRecord)`  
  _public_
- **ctor** `publish0(logRecord)`
- **method** `void publish0(@Nonnull LogRecord record)`  
  _private_
- **method** `void run()`  
  _public_
- **ctor** `setDaemon(true)`
- **method** `void setTerminal(String type)`  
  _public_
- **method** `boolean shouldPrintAnsi()`  
  _private_
- **method** `void shutdown()`  
  _public_
- **ctor** `start()`
- **ctor** `super("HytaleConsole")`
- **ctor** `write(msg)`
- **ctor** `write(msg)`

### Record `logRecord`

```java
Record logRecord
```

#### Methods / Constructors

- **ctor** `offer(logRecord)`
- **ctor** `publish0(logRecord)`

### Record `record`

```java
Record record
```

#### Fields

- `String msg`

#### Methods / Constructors

- **ctor** `catch(Exception ex)`
- **ctor** `catch(Exception exception)`
- **ctor** `catch(Exception exception)`
- **ctor** `catch(Exception exception)`
- **ctor** `flush()`
- **ctor** `flush()`
- **ctor** `format(record)`
- **ctor** `if(this.serrwriter != null)`
- **ctor** `if(this.serrwriter != null)`
- **method** `else if(this.soutwriter != null)`
- **ctor** `print(msg)`
- **ctor** `print(msg)`
- **ctor** `printStackTrace(System.err)`
- **ctor** `write(msg)`
- **ctor** `write(msg)`


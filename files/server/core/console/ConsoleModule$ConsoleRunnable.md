# server/core/console/ConsoleModule$ConsoleRunnable.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/console/ConsoleModule$ConsoleRunnable.java`

## Types

### class `ConsoleRunnable`

```java
class ConsoleRunnable implements Runnable /* */
```

#### Fields

- `String command`
- `ConsoleSender consoleSender`  
  _final_
- `Thread consoleThread`  
  _final_
- `boolean isDumb`
- `LineReader lineReader`  
  _final_
- `String terminalType`

#### Methods / Constructors

- **ctor** `catch(UserInterruptException e)`
- **ctor** `catch(EndOfFileException|java.io.IOError endOfFileException)`
- **method** `public ConsoleRunnable(LineReader lineReader, ConsoleSender consoleSender)`
- **ctor** `getType()`
- **ctor** `handleCommand(this.consoleSender, command)`
- **ctor** `if(command == null)`
- **method** `void interrupt()`  
  _public_
- **ctor** `interrupt()`
- **ctor** `readLine(isDumb ? null : "> ")`
- **method** `void run()`  
  _public_
- **ctor** `setDaemon(true)`
- **ctor** `shutdownServer(ShutdownReason.SIGINT)`
- **ctor** `start()`
- **ctor** `substring(1)`
- **method** `new Thread(this, "ConsoleThread")`
- **ctor** `trim()`


# server/core/console/ConsoleModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/console/ConsoleModule.java`

## Types

### class `ConsoleModule`

```java
public class ConsoleModule extends JavaPlugin /* */
```

#### Fields

- `TerminalBuilder builder`
- `String command`
- `ConsoleRunnable consoleRunnable`  
  _private_
- `ConsoleSender consoleSender`  
  _final_
- `Thread consoleThread`  
  _final_
- `ConsoleModule instance`  
  _static_
- `return instance`
- `boolean isDumb`
- `LineReader lineReader`
- `LineReader lineReader`  
  _final_
- `PluginManifest MANIFEST`  
  _final_
- `Terminal terminal`  
  _private_
- `String terminalType`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `builder()`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(UserInterruptException e)`
- **ctor** `catch(EndOfFileException|java.io.IOError endOfFileException)`
- **ctor** `close()`
- **ctor** `color(true)`
- **method** `public ConsoleModule(@Nonnull JavaPluginInit init)`
- **method** `new ConsoleRunnable(lineReader, ConsoleSender.INSTANCE)`
- **method** `public ConsoleRunnable(LineReader lineReader, ConsoleSender consoleSender)`
- **ctor** `dumb(true)`
- **method** `ConsoleModule get()`  
  _static_
- **method** `Terminal getTerminal()`  
  _public_
- **ctor** `getType()`
- **ctor** `handleCommand(this.consoleSender, command)`
- **ctor** `if(Constants.SINGLEPLAYER)`
- **ctor** `if(command == null)`
- **ctor** `interrupt()`
- **method** `void interrupt()`  
  _public_
- **ctor** `interrupt()`
- **ctor** `log("Failed to start console reader")`
- **ctor** `log("Restoring terminal...")`
- **ctor** `log("Failed to restore terminal!")`
- **ctor** `readLine(isDumb ? null : "> ")`
- **method** `void run()`  
  _public_
- **ctor** `setDaemon(true)`
- **method** `void setup()`  
  _protected_
- **method** `void shutdown()`  
  _protected_
- **ctor** `shutdownServer(ShutdownReason.SIGINT)`
- **ctor** `start()`
- **ctor** `substring(1)`
- **ctor** `super(init)`
- **method** `new Thread(this, "ConsoleThread")`
- **ctor** `trim()`

### class `ConsoleRunnable`

```java
static class ConsoleRunnable implements Runnable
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


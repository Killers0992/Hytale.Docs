# logger/backend/HytaleLogManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/logger/backend/HytaleLogManager.java`

## Types

### class `HytaleLogManager`

```java
public class HytaleLogManager extends LogManager
```

#### Fields

- `HytaleLoggerBackend backend`  
  _final_
- `HytaleLogManager instance`  
  _static_
- `Logger logger`

#### Methods / Constructors

- **method** `Level getLevel()`  
  _public_
- **ctor** `getLevel()`
- **ctor** `getLogger("Hytale")`
- **method** `Logger getLogger(@Nonnull String name)`  
  _public_
- **ctor** `getLogger(name)`
- **ctor** `getLoggerName()`
- **method** `String getName()`  
  _public_
- **method** `public HytaleJdkLogger(@Nonnull HytaleLoggerBackend backend)`
- **method** `public HytaleLogManager()`
- **method** `boolean isLoggable(@Nonnull Level level)`  
  _public_
- **ctor** `isLoggable(level)`
- **method** `void log(@Nonnull LogRecord record)`  
  _public_
- **ctor** `log(record)`
- **method** `void reset()`  
  _public_
- **ctor** `reset()`
- **method** `void reset0()`  
  _private_
- **ctor** `reset0()`
- **method** `void resetFinally()`  
  _static_
- **method** `void setLevel(@Nonnull Level newLevel)`  
  _public_
- **ctor** `setLevel(newLevel)`
- **ctor** `shutdown()`
- **ctor** `shutdown()`

### class `HytaleJdkLogger`

```java
static class HytaleJdkLogger extends Logger
```

#### Fields

- `HytaleLoggerBackend backend`  
  _final_

#### Methods / Constructors

- **method** `Level getLevel()`  
  _public_
- **ctor** `getLevel()`
- **ctor** `getLoggerName()`
- **method** `String getName()`  
  _public_
- **method** `public HytaleJdkLogger(@Nonnull HytaleLoggerBackend backend)`
- **method** `boolean isLoggable(@Nonnull Level level)`  
  _public_
- **ctor** `isLoggable(level)`
- **method** `void log(@Nonnull LogRecord record)`  
  _public_
- **ctor** `log(record)`
- **method** `void setLevel(@Nonnull Level newLevel)`  
  _public_
- **ctor** `setLevel(newLevel)`

### Record `record`

```java
Record record
```

#### Methods / Constructors

- **ctor** `log(record)`


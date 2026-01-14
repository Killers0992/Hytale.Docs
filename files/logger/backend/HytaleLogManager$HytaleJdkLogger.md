# logger/backend/HytaleLogManager$HytaleJdkLogger.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/logger/backend/HytaleLogManager$HytaleJdkLogger.java`

## Types

### class `HytaleJdkLogger`

```java
class HytaleJdkLogger extends Logger /* */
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


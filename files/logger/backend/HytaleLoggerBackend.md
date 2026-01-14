# logger/backend/HytaleLoggerBackend.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/logger/backend/HytaleLoggerBackend.java`

## Types

### class `HytaleLoggerBackend`

```java
public class HytaleLoggerBackend extends LoggerBackend
```

#### Fields

- `HytaleLoggerBackend> CACHE`
- `return false`
- `FileHandler fileHandler`
- `HytaleLoggerBackend hytaleLoggerBackend`
- `return hytaleLoggerBackend`
- `int i`
- `Level level`  
  _private_
- `Level level`
- `int levelValue`
- `Level> LOG_LEVEL_LOADER`
- `HytaleLoggerBackend logger`
- `return logger`
- `HytaleLoggerBackend logger`
- `return logger`
- `String name`  
  _final_
- `int OFF_VALUE`  
  _final_
- `Level old`
- `Level> onLevelChange`
- `HytaleLoggerBackend parent`  
  _final_
- `boolean propagateSentryToParent`  
  _private_
- `PrintStream REAL_SERR`  
  _final_
- `PrintStream REAL_SOUT`  
  _final_
- `HytaleLoggerBackend ROOT_LOGGER`  
  _final_
- `return ROOT_LOGGER`
- `HytaleSentryHandler sentryHandler`  
  _private_
- `CopyOnWriteArrayList<CopyOnWriteArrayList<LogRecord>> subscribers`  
  _private_
- `return true`

#### Methods / Constructors

- **ctor** `accept(old, newLevel)`
- **ctor** `add(logRecord)`
- **ctor** `add(subscriber)`
- **ctor** `apply(this.name)`
- **ctor** `computeIfAbsent(name, HytaleLoggerBackend::new)`
- **ctor** `computeIfAbsent(name, HytaleLoggerBackend::new)`
- **ctor** `for(int i = 0; i < this.subscribers.size()`
- **ctor** `forEach(HytaleLoggerBackend::loadLogLevel)`
- **ctor** `getFileHandler()`
- **method** `Level getLevel()`  
  _public_
- **method** `HytaleLoggerBackend getLogger()`  
  _static_
- **method** `HytaleLoggerBackend getLogger(@Nonnull String name)`  
  _static_
- **method** `return getLogger()`
- **method** `HytaleLoggerBackend getLogger(String name, BiConsumer<Level, Level> onLevelChange)`  
  _static_
- **method** `String getLoggerName()`  
  _public_
- **method** `HytaleLoggerBackend getSubLogger(String name)`  
  _public_
- **method** `void handleError(@Nonnull RuntimeException error, @Nonnull LogData badData)`  
  _public_
- **method** `new HytaleLoggerBackend("Hytale", null)`
- **method** `protected HytaleLoggerBackend(String name)`
- **method** `protected HytaleLoggerBackend(String name, HytaleLoggerBackend parent)`
- **method** `new HytaleLoggerBackend(this.name + "][" + this.name, this)`
- **method** `new HytaleSentryHandler(scope)`
- **ctor** `if(this.parent != null)`
- **ctor** `if(scope != null)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **method** `boolean isJunitTest()`  
  _static_
- **method** `boolean isLoggable(@Nonnull Level lvl)`  
  _public_
- **method** `void loadLevels(@Nonnull List<Map.Entry<String, Level>> list)`  
  _static_
- **ctor** `loadLogLevel()`
- **method** `void loadLogLevel()`  
  _public_
- **ctor** `loadLogLevel()`
- **ctor** `loadLogLevel()`
- **method** `void log(@Nonnull LogData data)`  
  _public_
- **method** `void log(@Nonnull LogRecord logRecord)`  
  _public_
- **ctor** `log(logRecord, false)`
- **method** `void log(@Nonnull LogRecord logRecord, boolean sentryHandled)`  
  _public_
- **ctor** `log(logRecord, sentryHandled)`
- **ctor** `log(logRecord)`
- **ctor** `publish(logRecord)`
- **ctor** `publish(logRecord)`
- **method** `void rawLog(String message)`  
  _static_
- **method** `public RawLogRecord(@Nonnull Level level, String msg)`
- **method** `void reloadLogLevels()`  
  _static_
- **ctor** `remove(subscriber)`
- **method** `void setIndent(int indent)`  
  _static_
- **ctor** `setLevel(Level.ALL)`
- **method** `void setLevel(@Nonnull Level newLevel)`  
  _public_
- **ctor** `setLevel(level)`
- **method** `void setOnLevelChange(BiConsumer<Level, Level> onLevelChange)`  
  _public_
- **ctor** `setOnLevelChange(onLevelChange)`
- **method** `void setPropagatesSentryToParent(boolean propagate)`  
  _public_
- **method** `void setSentryClient(@Nullable IScopes scope)`  
  _public_
- **method** `void subscribe(CopyOnWriteArrayList<LogRecord> subscriber)`  
  _static_
- **ctor** `super(level, msg)`
- **method** `void unsubscribe(CopyOnWriteArrayList<LogRecord> subscriber)`  
  _static_

### Record `logRecord`

```java
Record logRecord
```

#### Methods / Constructors

- **ctor** `log(logRecord, false)`

### Record `logRecord`

```java
Record logRecord
```

#### Fields

- `int i`

#### Methods / Constructors

- **ctor** `add(logRecord)`
- **ctor** `for(int i = 0; i < this.subscribers.size()`
- **ctor** `if(this.parent != null)`
- **ctor** `log(logRecord, sentryHandled)`
- **ctor** `log(logRecord)`
- **ctor** `publish(logRecord)`
- **ctor** `publish(logRecord)`

### class `RawLogRecord`

```java
static class RawLogRecord extends LogRecord
```

#### Methods / Constructors

- **method** `public RawLogRecord(@Nonnull Level level, String msg)`
- **ctor** `super(level, msg)`


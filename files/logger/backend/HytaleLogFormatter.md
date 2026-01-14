# logger/backend/HytaleLogFormatter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/logger/backend/HytaleLogFormatter.java`

## Types

### class `HytaleLogFormatter`

```java
public class HytaleLogFormatter extends Formatter
```

#### Fields

- `BooleanSupplier ansi`  
  _private_
- `boolean ansi`
- `Pattern ANSI_CONTROL_CODES`  
  _final_
- `String color`
- `DateTimeFormatter DATE_FORMATTER`  
  _final_
- `int i`
- `int levelLength`
- `String loggerName`
- `int maxModuleName`  
  _public_
- `int moduleNameTextSize`
- `StringBuilder sb`
- `int shorterCount`  
  _private_
- `StringWriter writer`

#### Methods / Constructors

- **ctor** `append(color)`
- **ctor** `append('[')`
- **ctor** `append(' ')`
- **ctor** `append(level)`
- **ctor** `append(level, 0, 6)`
- **ctor** `append("] ")`
- **ctor** `append('\n')`
- **ctor** `catch(RuntimeException e)`
- **ctor** `compile("\033\\[[;\\d]*m")`
- **method** `String format(@Nonnull LogRecord record)`  
  _public_
- **ctor** `getAsBoolean()`
- **ctor** `getLoggerName()`
- **ctor** `getMessage()`
- **ctor** `getName()`
- **method** `public HytaleLogFormatter(BooleanSupplier ansi)`
- **ctor** `if(record instanceof HytaleLoggerBackend.RawLogRecord)`
- **method** `else if(moduleNameTextSize < this.maxModuleName)`
- **ctor** `if(ansi)`
- **ctor** `if(levelLength < 6)`
- **ctor** `intValue()`
- **ctor** `length()`
- **ctor** `ofPattern("yyyy/MM/dd HH:mm:ss")`
- **ctor** `replaceAll("")`
- **method** `new StringWriter()`
- **method** `String stripAnsi(@Nonnull String message)`  
  _static_
- **ctor** `toString()`

### Record `record`

```java
Record record
```

#### Fields

- `boolean ansi`
- `String color`
- `int i`
- `int levelLength`
- `String loggerName`
- `int moduleNameTextSize`
- `StringBuilder sb`
- `StringWriter writer`

#### Methods / Constructors

- **ctor** `append(color)`
- **ctor** `append('[')`
- **ctor** `append(' ')`
- **ctor** `append(level)`
- **ctor** `append(level, 0, 6)`
- **ctor** `append("] ")`
- **ctor** `append('\n')`
- **ctor** `catch(RuntimeException e)`
- **ctor** `getAsBoolean()`
- **ctor** `getLoggerName()`
- **ctor** `getMessage()`
- **ctor** `getName()`
- **ctor** `if(record instanceof HytaleLoggerBackend.RawLogRecord)`
- **method** `else if(moduleNameTextSize < this.maxModuleName)`
- **ctor** `if(ansi)`
- **ctor** `if(levelLength < 6)`
- **ctor** `intValue()`
- **ctor** `length()`
- **method** `new StringWriter()`
- **ctor** `toString()`

### record `instanceof`

```java
record instanceof
```


# logger/sentry/HytaleSentryHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/logger/sentry/HytaleSentryHandler.java`

## Types

### class `HytaleSentryHandler`

```java
public class HytaleSentryHandler extends Handler /* */
```

#### Fields

- `Object[] arguments`
- `SentryAttributes attributes`
- `Breadcrumb breadcrumb`
- `return breadcrumb`
- `String className`
- `SentryEvent event`
- `return event`
- `ExceptionMechanismException exceptionMechanismException`
- `String formatted`
- `return formatted`
- `String formattedMessage`
- `Hint hint`
- `Hint hint`
- `String loggerName`
- `LogManager manager`
- `Mechanism mechanism`
- `String MECHANISM_TYPE`  
  _final_
- `String message`
- `return message`
- `String message`
- `Level minimumBreadcrumbLevel`  
  _private_
- `String minimumBreadCrumbLevel`
- `Level minimumEventLevel`  
  _private_
- `String minimumEventLevel`
- `Level minimumLevel`  
  _private_
- `String minimumLevel`
- `return null`
- `SentryLogParameters params`
- `boolean printfStyle`  
  _private_
- `List<String> result`
- `return result`
- `IScopes scope`  
  _final_
- `SentryLogLevel sentryLevel`
- `Message sentryMessage`
- `String THREAD_ID`  
  _final_
- `Throwable throwable`

#### Methods / Constructors

- **ctor** `addPackage("maven:io.sentry:sentry-jul", "8.29.0")`
- **method** `new Breadcrumb()`
- **ctor** `captureLog(record)`
- **method** `void captureLog(@Nonnull LogRecord loggingEvent)`  
  _protected_
- **ctor** `catch(RuntimeException e)`
- **ctor** `catch(RuntimeException runtimeException)`
- **ctor** `catch(RuntimeException e)`
- **ctor** `catch(RuntimeException e)`
- **ctor** `catch(RuntimeException runtimeException)`
- **ctor** `catch(RuntimeException e)`
- **method** `void close()`  
  _public_
- **ctor** `close()`
- **ctor** `create(attributes)`
- **method** `Breadcrumb createBreadcrumb(@Nonnull LogRecord record)`  
  _private_
- **method** `SentryEvent createEvent(@Nonnull LogRecord record)`
- **method** `void flush()`  
  _public_
- **ctor** `for(Object argument : arguments)`
- **ctor** `format(message, parameters)`
- **ctor** `format(message, parameters)`
- **method** `SentryLevel formatLevel(@Nonnull Level level)`  
  _static_
- **method** `return formatMessage(message, arguments)`
- **method** `String formatMessage(@Nonnull String message, @Nullable Object[] parameters)`  
  _private_
- **ctor** `getLoggerName()`
- **ctor** `getLogManager()`
- **ctor** `getMessage()`
- **ctor** `getMessage()`
- **method** `Level getMinimumBreadcrumbLevel()`  
  _public_
- **method** `Level getMinimumEventLevel()`  
  _public_
- **method** `Level getMinimumLevel()`  
  _public_
- **ctor** `getName()`
- **ctor** `getParameters()`
- **ctor** `getProperty(className + ".minimumBreadcrumbLevel")`
- **ctor** `getProperty(className + ".minimumEventLevel")`
- **ctor** `getProperty(className + ".minimumLevel")`
- **ctor** `getThrown()`
- **method** `new Hint()`
- **method** `new Hint()`
- **method** `public HytaleSentryHandler(@Nonnull IScopes scope)`
- **ctor** `HytaleSentryHandler(@Nonnull IScopes scope, boolean configureFromLogManager)`
- **ctor** `if(configureFromLogManager)`
- **ctor** `if(arguments != null)`
- **ctor** `if(minimumBreadCrumbLevel != null)`
- **ctor** `if(minimumEventLevel != null)`
- **ctor** `if(minimumLevel != null)`
- **ctor** `if(throwable != null)`
- **ctor** `if(arguments != null)`
- **ctor** `if(argument != null)`
- **ctor** `if(this.printfStyle)`
- **method** `boolean isLoggable(@Nonnull LogRecord record)`  
  _public_
- **method** `boolean isPrintfStyle()`  
  _public_
- **ctor** `log(sentryLevel, params, formattedMessage, arguments)`
- **ctor** `maybeFormatted(arguments, message)`
- **method** `String maybeFormatted(@Nonnull Object[] arguments, @Nonnull String message)`  
  _private_
- **method** `new Mechanism()`
- **method** `new Message()`
- **ctor** `of(new SentryAttribute[0])`
- **method** `Level parseLevelOrDefault(@Nonnull String levelName)`  
  _private_
- **method** `void publish(@Nonnull LogRecord record)`  
  _public_
- **ctor** `reportError("An exception occurred while creating a new event in Sentry", e, 1)`
- **ctor** `reportError("An exception occurred while closing the Sentry connection", e, 3)`
- **ctor** `retrieveProperties()`
- **method** `void retrieveProperties()`  
  _private_
- **ctor** `set("syntheticException", record)`
- **ctor** `set("jul:logRecord", record)`
- **ctor** `setMessage(message)`
- **ctor** `setMessage(sentryMessage)`
- **method** `void setMinimumBreadcrumbLevel(@Nullable Level minimumBreadcrumbLevel)`  
  _public_
- **method** `void setMinimumEventLevel(@Nullable Level minimumEventLevel)`  
  _public_
- **method** `void setMinimumLevel(@Nullable Level minimumLevel)`  
  _public_
- **ctor** `setOrigin("auto.log.jul.hytale")`
- **method** `void setPrintfStyle(boolean printfStyle)`  
  _public_
- **ctor** `setType("JulSentryHandler")`
- **ctor** `this(scope, true)`
- **method** `List<String> toParams(@Nullable Object[] arguments)`  
  _private_
- **method** `SentryLogLevel toSentryLogLevel(@Nonnull Level level)`  
  _static_

### Record `record`

```java
Record record
```

#### Fields

- `Hint hint`
- `Hint hint`

#### Methods / Constructors

- **ctor** `captureLog(record)`
- **ctor** `catch(RuntimeException e)`
- **method** `new Hint()`
- **method** `new Hint()`
- **ctor** `reportError("An exception occurred while creating a new event in Sentry", e, 1)`
- **ctor** `set("syntheticException", record)`
- **ctor** `set("jul:logRecord", record)`

### Record `loggingEvent`

```java
Record loggingEvent
```

#### Fields

- `Object[] arguments`
- `SentryAttributes attributes`
- `String formattedMessage`
- `String message`
- `SentryLogParameters params`
- `SentryLogLevel sentryLevel`

#### Methods / Constructors

- **ctor** `create(attributes)`
- **ctor** `getMessage()`
- **ctor** `getParameters()`
- **ctor** `log(sentryLevel, params, formattedMessage, arguments)`
- **ctor** `maybeFormatted(arguments, message)`
- **ctor** `of(new SentryAttribute[0])`
- **ctor** `setOrigin("auto.log.jul.hytale")`

### Record `record`

```java
Record record
```

#### Fields

- `Breadcrumb breadcrumb`
- `return breadcrumb`

#### Methods / Constructors

- **method** `new Breadcrumb()`
- **ctor** `catch(RuntimeException e)`

### Record `record`

```java
Record record
```

#### Fields

- `SentryEvent event`
- `return event`
- `ExceptionMechanismException exceptionMechanismException`
- `Mechanism mechanism`
- `String message`
- `Message sentryMessage`
- `Throwable throwable`

#### Methods / Constructors

- **ctor** `catch(RuntimeException runtimeException)`
- **ctor** `getMessage()`
- **ctor** `getThrown()`
- **ctor** `if(throwable != null)`
- **method** `new Mechanism()`
- **method** `new Message()`
- **ctor** `setMessage(message)`
- **ctor** `setMessage(sentryMessage)`
- **ctor** `setType("JulSentryHandler")`

### class `DropSentryFilter`

```java
final class DropSentryFilter implements Filter
```

#### Fields

- `String loggerName`

#### Methods / Constructors

- **ctor** `getLoggerName()`
- **method** `boolean isLoggable(@Nonnull LogRecord record)`  
  _public_

### Record `record`

```java
Record record
```

#### Fields

- `String loggerName`

#### Methods / Constructors

- **ctor** `getLoggerName()`


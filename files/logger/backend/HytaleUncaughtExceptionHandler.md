# logger/backend/HytaleUncaughtExceptionHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/logger/backend/HytaleUncaughtExceptionHandler.java`

## Types

### class `HytaleUncaughtExceptionHandler`

```java
public class HytaleUncaughtExceptionHandler implements Thread.UncaughtExceptionHandler
```

#### Fields

- `HytaleUncaughtExceptionHandler INSTANCE`  
  _final_

#### Methods / Constructors

- **method** `new HytaleUncaughtExceptionHandler()`
- **ctor** `log("Exception in thread: %s", t)`
- **ctor** `setDefaultUncaughtExceptionHandler(INSTANCE)`
- **method** `void setup()`  
  _static_
- **method** `void uncaughtException(Thread t, Throwable e)`  
  _public_


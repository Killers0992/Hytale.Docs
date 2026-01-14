# server/core/ShutdownReason.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/ShutdownReason.java`

## Types

### class `ShutdownReason`

```java
public class ShutdownReason
```

#### Fields

- `ShutdownReason AUTH_FAILED`  
  _final_
- `ShutdownReason CLIENT_GONE`  
  _final_
- `ShutdownReason CRASH`  
  _final_
- `int exitCode`  
  _final_
- `String message`  
  _final_
- `ShutdownReason MISSING_REQUIRED_PLUGIN`  
  _final_
- `ShutdownReason SHUTDOWN`  
  _final_
- `ShutdownReason SIGINT`  
  _final_
- `ShutdownReason VALIDATE_ERROR`  
  _final_
- `ShutdownReason WORLD_GEN`  
  _final_

#### Methods / Constructors

- **method** `int getExitCode()`  
  _public_
- **method** `String getMessage()`  
  _public_
- **method** `new ShutdownReason(130)`
- **method** `new ShutdownReason(0)`
- **method** `new ShutdownReason(1)`
- **method** `new ShutdownReason(2)`
- **method** `new ShutdownReason(3)`
- **method** `new ShutdownReason(4)`
- **method** `new ShutdownReason(5)`
- **method** `new ShutdownReason(6)`
- **method** `public ShutdownReason(int exitCode)`
- **method** `public ShutdownReason(int exitCode, String message)`
- **method** `new ShutdownReason(this.exitCode, message)`
- **ctor** `this(exitCode, null)`
- **method** `String toString()`  
  _public_
- **method** `ShutdownReason withMessage(String message)`  
  _public_


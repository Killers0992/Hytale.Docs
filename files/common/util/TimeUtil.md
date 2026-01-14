# common/util/TimeUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/util/TimeUtil.java`

## Types

### class `TimeUtil`

```java
public class TimeUtil
```

#### Fields

- `long diff`
- `int durNanos`
- `long durSeconds`
- `int res`
- `return res`

#### Methods / Constructors

- **ctor** `catch(DateTimeException|ArithmeticException e)`
- **ctor** `catch(DateTimeException e2)`
- **ctor** `compare(seconds, durSeconds)`
- **method** `int compareDifference(@Nonnull Instant from, @Nonnull Instant to, @Nonnull Duration duration)`  
  _static_
- **ctor** `getLong(ChronoField.NANO_OF_SECOND)`
- **ctor** `getNano()`
- **ctor** `getSeconds()`
- **ctor** `if(seconds > 0L && nanos < 0L)`
- **method** `else if(seconds < 0L && nanos > 0L)`
- **ctor** `until(to, ChronoUnit.NANOS)`
- **ctor** `until(to, ChronoUnit.SECONDS)`


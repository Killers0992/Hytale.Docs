# common/benchmark/TimeRecorder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/benchmark/TimeRecorder.java`

## Types

### class `TimeRecorder`

```java
public class TimeRecorder extends ContinuousValueRecorder /* */
```

#### Fields

- `String DEFAULT_COLUMN_FORMAT_HEADER`  
  _final_
- `String DEFAULT_COLUMN_FORMAT_VALUE`  
  _final_
- `String DEFAULT_COLUMN_SEPARATOR`  
  _final_
- `String[] DEFAULT_COLUMNS`  
  _final_
- `s Min`
- `double NANOS_TO_SECONDS`  
  _final_

#### Methods / Constructors

- **method** `double end(long start)`  
  _public_
- **method** `return format(secs, "s")`
- **method** `return format(secs, "ms")`
- **method** `return format(secs, "us")`
- **method** `return format(secs, "ns")`
- **method** `String format(double val, String suffix)`  
  _static_
- **method** `void formatHeader(@Nonnull Formatter formatter)`  
  _public_
- **ctor** `formatHeader(formatter, "|%-6.6s")`
- **method** `void formatHeader(@Nonnull Formatter formatter, @Nonnull String columnFormatHeader)`  
  _public_
- **method** `String formatTime(double secs)`  
  _static_
- **method** `void formatValues(@Nonnull Formatter formatter)`  
  _public_
- **ctor** `formatValues(formatter, "|%6.6s")`
- **method** `void formatValues(@Nonnull Formatter formatter, @Nonnull String columnFormatValue)`  
  _public_
- **ctor** `nanoTime()`
- **method** `return record(nanos * 1.0E-9D)`
- **method** `double recordNanos(long nanos)`  
  _public_
- **ctor** `round(val)`
- **method** `long start()`  
  _public_
- **method** `String toString()`  
  _public_


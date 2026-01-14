# common/benchmark/DiscreteValueRecorder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/benchmark/DiscreteValueRecorder.java`

## Types

### class `DiscreteValueRecorder`

```java
public class DiscreteValueRecorder
```

#### Fields

- `long count`  
  _protected_
- `String DEFAULT_COLUMN_FORMAT_HEADER`  
  _final_
- `String DEFAULT_COLUMN_FORMAT_VALUE`  
  _final_
- `String DEFAULT_COLUMN_SEPARATOR`  
  _final_
- `String[] DEFAULT_COLUMNS`  
  _final_
- `long maxValue`  
  _protected_
- `s Min`
- `long minValue`  
  _protected_
- `long sumValues`  
  _protected_

#### Methods / Constructors

- **method** `public DiscreteValueRecorder()`
- **method** `void formatHeader(@Nonnull Formatter formatter)`  
  _public_
- **ctor** `formatHeader(formatter, "|%-6.6s")`
- **method** `void formatHeader(@Nonnull Formatter formatter, @Nonnull String columnFormatHeader)`  
  _public_
- **method** `void formatValues(@Nonnull Formatter formatter)`  
  _public_
- **ctor** `formatValues(formatter, "|%6.6s")`
- **method** `void formatValues(@Nonnull Formatter formatter, @Nonnull String columnFormatValue)`  
  _public_
- **method** `long getAverage(long def)`  
  _public_
- **method** `long getAverage()`  
  _public_
- **method** `return getAverage(0L)`
- **method** `long getCount()`  
  _public_
- **method** `long getMaxValue(long def)`  
  _public_
- **method** `long getMaxValue()`  
  _public_
- **method** `return getMaxValue(0L)`
- **method** `long getMinValue(long def)`  
  _public_
- **method** `long getMinValue()`  
  _public_
- **method** `return getMinValue(0L)`
- **method** `void record(long value)`  
  _public_
- **ctor** `reset()`
- **method** `void reset()`  
  _public_
- **method** `String toString()`  
  _public_


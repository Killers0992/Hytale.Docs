# common/benchmark/TimeDistributionRecorder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/benchmark/TimeDistributionRecorder.java`

## Types

### class `TimeDistributionRecorder`

```java
public class TimeDistributionRecorder extends TimeRecorder /* */
```

#### Fields

- `double exp`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int index`
- `return index`
- `double indexDbl`
- `< length`
- `< length`
- `double logSecs`
- `int logSteps`  
  _protected_
- `int maxLogRange`  
  _protected_
- `int minLogRange`  
  _protected_
- `double norm`
- `double secs`
- `return secs`
- `StringBuilder stringBuilder`
- `long[] valueBins`  
  _protected_

#### Methods / Constructors

- **ctor** `ceil(indexDbl)`
- **ctor** `clamp(logSteps, 2, 10)`
- **ctor** `for(int i = 0, length = this.valueBins.length; i < length;)`
- **ctor** `for(int i = 0, length = this.valueBins.length; i < length;)`
- **ctor** `for(int i = 0; i < size()`
- **ctor** `for(int i = 0; i < size()`
- **ctor** `for(int i = 0; i < size()`
- **method** `void formatHeader(@Nonnull Formatter formatter, @Nonnull String columnFormatHeader)`  
  _public_
- **ctor** `formatHeader(formatter, columnFormatHeader)`
- **method** `void formatValues(@Nonnull Formatter formatter, @Nonnull String columnFormatValue)`  
  _public_
- **ctor** `formatValues(formatter, 0L, columnFormatValue)`
- **method** `void formatValues(@Nonnull Formatter formatter, long normalValue)`  
  _public_
- **ctor** `formatValues(formatter, normalValue, "|%6.6s")`
- **method** `void formatValues(@Nonnull Formatter formatter, long normalValue, @Nonnull String columnFormatValue)`  
  _public_
- **ctor** `formatValues(formatter, columnFormatValue)`
- **method** `long get(int index)`  
  _public_
- **ctor** `if(index < 0)`
- **method** `else if(index >= this.valueBins.length)`
- **ctor** `if(index < 0)`
- **method** `else if(index >= this.valueBins.length)`
- **method** `new IllegalArgumentException("Max seconds must be between 100 milli secs and 1 micro sec")`
- **method** `new IllegalArgumentException("Min seconds must be between 100 milli secs and 1 micro sec")`
- **method** `new IllegalArgumentException("Max seconds must be larger than min seconds")`
- **method** `new IllegalArgumentException("LogSteps must be between 2 and 10")`
- **method** `double indexToTime(int index)`  
  _public_
- **ctor** `log10(secs)`
- **ctor** `pow(10.0D, exp)`
- **method** `double recordNanos(long nanos)`  
  _public_
- **ctor** `recordNanos(nanos)`
- **method** `void reset()`  
  _public_
- **ctor** `reset()`
- **method** `int size()`  
  _public_
- **ctor** `this(maxSecs, minSecs, 5)`
- **ctor** `this(0.1D, 1.0E-5D)`
- **method** `public TimeDistributionRecorder(double maxSecs, double minSecs, int logSteps)`
- **method** `public TimeDistributionRecorder(double maxSecs, double minSecs)`
- **method** `public TimeDistributionRecorder()`
- **method** `int timeToIndex(double secs)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`


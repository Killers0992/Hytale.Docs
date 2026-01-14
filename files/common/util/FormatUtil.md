# common/util/FormatUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/util/FormatUtil.java`

## Types

### class `FormatUtil`

```java
public class FormatUtil
```

#### Fields

- `double average`
- `double average`
- `double average`
- `long averageNanos`
- `long averageNanos`
- `long DAY_AS_NANOS`  
  _final_
- `int exp`
- `return false`
- `return false`
- `boolean hasHours`
- `long HOUR_AS_NANOS`  
  _final_
- `TimeUnit largestUnit`
- `TimeUnit largestUnit`
- `long max`
- `double max`
- `double max`
- `double max`
- `long MICOSECOND_AS_NANOS`  
  _final_
- `long MILLISECOND_AS_NANOS`  
  _final_
- `long min`
- `double min`
- `double min`
- `double min`
- `long MINUTE_AS_NANOS`  
  _final_
- `long nanos`
- `String[] NUMBER_SUFFIXES`  
  _final_
- `boolean p`
- `long range`
- `double range`
- `double range`
- `long range`
- `long rangeNanos`
- `int roundValue`
- `int roundValue`
- `int roundValue`
- `StringBuilder sb`
- `long SECOND_AS_NANOS`  
  _final_
- `AtomicLong time`
- `long timeInUnitTo`
- `String> timeUnitToShortString`
- `return true`
- `int unit`
- `String unitStr`
- `String unitStr`

#### Methods / Constructors

- **method** `String addNumberSuffix(int i)`  
  _static_
- **ctor** `append(' ')`
- **ctor** `append(timeInUnitTo)`
- **ctor** `append(' ')`
- **ctor** `append(after)`
- **ctor** `applyAsDouble(average1)`
- **method** `new AtomicLong(value)`
- **method** `String bytesToString(long bytes)`  
  _static_
- **method** `return bytesToString(bytes, false)`
- **method** `String bytesToString(long bytes, boolean si)`  
  _static_
- **ctor** `convert(range * roundValue, timeUnit)`
- **ctor** `convert(value * roundValue, timeUnit)`
- **ctor** `for(Object arg : args)`
- **ctor** `format(format, new Object[] { arg })`
- **method** `void formatArgs(@Nonnull Formatter formatter, @Nonnull String format, @Nonnull Object... args)`  
  _static_
- **method** `void formatArray(@Nonnull Formatter formatter, @Nonnull String format, @Nonnull Object[] args)`  
  _static_
- **ctor** `formatArray(formatter, format, args)`
- **ctor** `get(largestUnit)`
- **ctor** `get(largestUnit)`
- **ctor** `getAverage()`
- **ctor** `getAverage()`
- **ctor** `getMax()`
- **ctor** `getMin()`
- **ctor** `if(nanos > MICOSECOND_AS_NANOS)`
- **method** `TimeUnit largestUnit(long value, @Nonnull TimeUnit unit)`  
  _static_
- **ctor** `largestUnit(value, timeUnit)`
- **ctor** `max(min, max)`
- **ctor** `max(min, max)`
- **method** `String nanosToString(long nanos)`  
  _static_
- **ctor** `pow(10.0D, rounding)`
- **ctor** `pow(10.0D, rounding)`
- **ctor** `pow(10.0D, rounding)`
- **method** `String simpleFormat(long min1, double average1, long max1, @Nonnull DoubleUnaryOperator doubleFunction, int rounding)`  
  _static_
- **method** `return simpleFormat(rounding, average, range)`
- **method** `String simpleFormat(@Nonnull Metric metric)`  
  _static_
- **method** `return simpleFormat(metric, 2)`
- **method** `String simpleFormat(@Nonnull Metric metric, int rounding)`  
  _static_
- **method** `return simpleFormat(rounding, average, range)`
- **method** `String simpleFormat(int rounding, double average, double range)`  
  _static_
- **method** `String simpleTimeUnitFormat(@Nonnull Metric metric, @Nonnull TimeUnit timeUnit, int rounding)`  
  _static_
- **method** `return simpleTimeUnitFormat(metric, timeUnit, largestUnit, rounding)`
- **method** `String simpleTimeUnitFormat(@Nonnull Metric metric, TimeUnit timeUnit, @Nonnull TimeUnit largestUnit, int rounding)`  
  _static_
- **method** `return simpleTimeUnitFormat(min, average, max, timeUnit, largestUnit, rounding)`
- **method** `String simpleTimeUnitFormat(long min, double average, long max, TimeUnit timeUnit, @Nonnull TimeUnit largestUnit, int rounding)`  
  _static_
- **method** `String simpleTimeUnitFormat(long value, @Nonnull TimeUnit timeUnit, int rounding)`  
  _static_
- **method** `new StringBuilder()`
- **ctor** `switch(i % 100)`
- **ctor** `timeToStringPart(time, sb, p, timeUnit, TimeUnit.DAYS, "days", false, paddingBetween)`
- **ctor** `timeToStringPart(time, sb, p, timeUnit, TimeUnit.HOURS, ":", true, paddingBetween)`
- **ctor** `timeToStringPart(time, sb, p, timeUnit, TimeUnit.MINUTES, hasHours ? ":" : "min", false, paddingBetween)`
- **ctor** `timeToStringPart(time, sb, p, timeUnit, TimeUnit.SECONDS, hasHours ? "" : "sec", !hasHours, paddingBetween)`
- **ctor** `timeToStringPart(time, sb, p, timeUnit, TimeUnit.MILLISECONDS, "ms", true, paddingBetween)`
- **ctor** `timeToStringPart(time, sb, p, timeUnit, TimeUnit.MICROSECONDS, "us", true, paddingBetween)`
- **ctor** `timeToStringPart(time, sb, p, timeUnit, TimeUnit.NANOSECONDS, "ns", true, paddingBetween)`
- **method** `boolean timeToStringPart(@Nonnull AtomicLong time, @Nonnull StringBuilder sb, boolean previous, @Nonnull TimeUnit timeUnitFrom, @Nonnull TimeUnit timeUnitTo, String after, boolean paddingBefore, boolean paddingBetween)`  
  _static_
- **method** `String timeUnitToString(@Nonnull Metric metric, @Nonnull TimeUnit timeUnit)`  
  _static_
- **method** `String timeUnitToString(long value, @Nonnull TimeUnit timeUnit)`  
  _static_
- **method** `return timeUnitToString(value, timeUnit, false)`
- **method** `String timeUnitToString(long value, @Nonnull TimeUnit timeUnit, boolean paddingBetween)`  
  _static_
- **method** `return timeUnitToString(nanos, TimeUnit.NANOSECONDS)`
- **ctor** `toNanos(1L)`
- **ctor** `toNanos(1L)`
- **ctor** `toNanos(1L)`
- **ctor** `toNanos(1L)`
- **ctor** `toNanos(1L)`
- **ctor** `toNanos(1L)`
- **ctor** `toNanos(value)`
- **ctor** `toString()`


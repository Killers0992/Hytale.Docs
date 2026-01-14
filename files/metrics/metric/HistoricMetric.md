# metrics/metric/HistoricMetric.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/metrics/metric/HistoricMetric.java`

## Types

### class `HistoricMetric`

```java
public class HistoricMetric
```

#### Fields

- `AverageCollector average`
- `int bufferSize`  
  _final_
- `int bufferSize`
- `< bufferSize`
- `int bufferSize`
- `< bufferSize`
- `int bufferSize`
- `long[] data`
- `return data`
- `long[] data`
- `return data`
- `HistoricMetric[] EMPTY_ARRAY`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `long last`
- `int length`
- `int length`
- `int length`
- `long longestPeriod`
- `long max`
- `return max`
- `Codec<HistoricMetric> METRICS_CODEC`  
  _final_
- `long min`
- `return min`
- `long minimumInterval`  
  _final_
- `long nanos`
- `int nextIndex`
- `int nextIndex`
- `< nextIndex`
- `< nextIndex`
- `int nextIndex`
- `< nextIndex`
- `< nextIndex`
- `int nextIndex`
- `int nextIndex`
- `int nextIndex`
- `long oldestPossibleTimestamp`
- `long oldValue`
- `AverageCollector[] periodAverages`  
  _final_
- `AverageCollector[] periodAverages`
- `int periodIndex`
- `int periodLength`
- `< periodLength`
- `LongList periods`  
  _final_
- `long[] periodsNanos`  
  _final_
- `long[] periodsNanos`
- `int start`
- `int start`
- `int start`
- `int start`
- `int start`
- `int[] startIndices`  
  _final_
- `int[] startIndices`
- `return this`
- `long[] timestamps`  
  _final_
- `long[] timestamps`
- `long[] timestamps`
- `long value`
- `long value`
- `long value`
- `long value`
- `long value`
- `long value`
- `long[] values`  
  _final_
- `long[] values`
- `long[] values`
- `long[] values`
- `long[] values`

#### Methods / Constructors

- **method** `void add(long timestampNanos, long value)`  
  _public_
- **ctor** `add(value)`
- **ctor** `add(nanos)`
- **method** `Builder addPeriod(long period, @Nonnull TimeUnit unit)`  
  _public_
- **ctor** `arraycopy(timestamps, start, data, 0, length)`
- **ctor** `arraycopy(timestamps, 0, data, length, nextIndex)`
- **ctor** `arraycopy(values, start, data, 0, length)`
- **ctor** `arraycopy(values, 0, data, length, nextIndex)`
- **ctor** `arraycopy(timestamps, 0, this.timestamps, 0, length)`
- **ctor** `arraycopy(values, 0, this.values, 0, values.length)`
- **method** `new AverageCollector()`
- **ctor** `build()`
- **method** `HistoricMetric build()`  
  _public_
- **method** `Builder builder(long minimumInterval, @Nonnull TimeUnit unit)`  
  _static_
- **method** `new Builder(minimumInterval, unit)`
- **method** `private Builder(long minimumInterval, @Nonnull TimeUnit unit)`
- **method** `long calculateMax(int periodIndex)`  
  _public_
- **method** `long calculateMin(int periodIndex)`  
  _public_
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `copyOfRange(timestamps, start, nextIndex)`
- **ctor** `copyOfRange(values, start, nextIndex)`
- **ctor** `fastCeil(longestPeriod / builder.minimumInterval)`
- **ctor** `fill(this.timestamps, Long.MAX_VALUE)`
- **ctor** `fill(this.startIndices, 0)`
- **ctor** `fill(this.timestamps, Long.MAX_VALUE)`
- **ctor** `fill(this.values, 0L)`
- **ctor** `for(int i = 0; i < this.periodAverages.length;)`
- **ctor** `for(long period : this.periodsNanos)`
- **ctor** `for(int i = start; i < nextIndex; i++)`
- **ctor** `for(i = start; i < bufferSize; i++)`
- **ctor** `for(i = 0; i < nextIndex; i++)`
- **ctor** `for(int i = start; i < nextIndex; i++)`
- **ctor** `for(i = start; i < bufferSize; i++)`
- **ctor** `for(i = 0; i < nextIndex; i++)`
- **ctor** `for(int i = 0; i < periodLength; i++)`
- **ctor** `for(int i = length - 2; i >= 0; i--)`
- **ctor** `for(; periodIndex < this.periodsNanos.length; periodIndex++)`
- **ctor** `for(int i = 0; i < this.periods.size()`
- **ctor** `get()`
- **method** `long[] getAllTimestamps()`  
  _public_
- **method** `long[] getAllValues()`  
  _public_
- **method** `double getAverage(int periodIndex)`  
  _public_
- **method** `long getLastValue()`  
  _public_
- **method** `long[] getPeriodsNanos()`  
  _public_
- **method** `long[] getTimestamps(int periodIndex)`  
  _public_
- **method** `return getTimestamps(this.periodsNanos.length - 1)`
- **method** `long[] getValues(int periodIndex)`  
  _public_
- **method** `return getValues(this.periodsNanos.length - 1)`
- **method** `private HistoricMetric()`
- **method** `private HistoricMetric(@Nonnull Builder builder)`
- **method** `new HistoricMetric(this)`
- **ctor** `if(start < nextIndex)`
- **ctor** `if(start < nextIndex)`
- **ctor** `if(start < nextIndex)`
- **ctor** `if(start < nextIndex)`
- **ctor** `if(last - timestamps[i] >= this.periodsNanos[periodIndex])`
- **ctor** `if(periodIndex < this.periodsNanos.length)`
- **method** `new IllegalArgumentException("Period's must be increasing in length")`
- **method** `new LongArrayList()`
- **ctor** `remove(oldValue)`
- **method** `void setAllTimestamps(@Nonnull long[] timestamps)`  
  _public_
- **method** `void setAllValues(@Nonnull long[] values)`  
  _public_
- **ctor** `toLongArray()`
- **ctor** `toNanos(minimumInterval)`
- **ctor** `toNanos(period)`
- **method** `new UnsupportedOperationException("Not supported")`
- **method** `new UnsupportedOperationException("Not supported")`
- **method** `new UnsupportedOperationException("Not supported")`
- **method** `new UnsupportedOperationException("Not supported")`
- **ctor** `while(timestamps[start] < oldestPossibleTimestamp)`

### class `Builder`

```java
static class Builder
```

#### Fields

- `int i`
- `long minimumInterval`  
  _final_
- `long nanos`
- `LongList periods`  
  _final_
- `return this`

#### Methods / Constructors

- **ctor** `add(nanos)`
- **method** `Builder addPeriod(long period, @Nonnull TimeUnit unit)`  
  _public_
- **method** `HistoricMetric build()`  
  _public_
- **method** `private Builder(long minimumInterval, @Nonnull TimeUnit unit)`
- **ctor** `for(int i = 0; i < this.periods.size()`
- **method** `new HistoricMetric(this)`
- **method** `new IllegalArgumentException("Period's must be increasing in length")`
- **method** `new LongArrayList()`
- **ctor** `toNanos(minimumInterval)`
- **ctor** `toNanos(period)`


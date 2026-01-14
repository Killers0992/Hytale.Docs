# metrics/metric/HistoricMetric$Builder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/metrics/metric/HistoricMetric$Builder.java`

## Types

### class `Builder`

```java
public class Builder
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


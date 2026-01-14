# metrics/MetricsRegistry$Metric.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/metrics/MetricsRegistry$Metric.java`

## Types

### class `Metric`

```java
class Metric
```

#### Fields

- `Codec<R> codec`  
  _final_
- `MetricsRegistry<R>> codecFunc`
- `R> func`
- `R value`

#### Methods / Constructors

- **ctor** `apply(t)`
- **ctor** `apply(value)`
- **method** `BsonValue encode(T t, ExtraInfo extraInfo)`  
  _public_
- **ctor** `encode(null, extraInfo)`
- **ctor** `encode(value, extraInfo)`
- **method** `Codec<R> getCodec(R value)`  
  _public_
- **ctor** `if(this.func == null)`
- **method** `public Metric(@Nullable Function<T, R> func, @Nullable Codec<R> codec)`
- **method** `public Metric(@Nullable Function<T, R> func, @Nullable Function<R, MetricsRegistry<R>> codecFunc)`


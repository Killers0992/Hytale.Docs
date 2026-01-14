# metrics/MetricsRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/metrics/MetricsRegistry.java`

## Types

### class `MetricsRegistry`

```java
public class MetricsRegistry implements Codec<T> /* */
```

#### Fields

- `MetricProvider> appendFunc`
- `BsonDocument bson`
- `BsonValue bson`
- `BsonDocumentCodec BSON_DOCUMENT_CODEC`  
  _final_
- `Codec<R> codec`  
  _final_
- `MetricsRegistry<R>> codecFunc`
- `BsonDocument document`
- `EncoderContext ENCODER_CONTEXT`  
  _final_
- `ExtraInfo extraInfo`
- `Path file`
- `return file`
- `R> func`
- `int i`
- `JsonWriterSettings JSON_SETTINGS`  
  _final_
- `String key`
- `StampedLock lock`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `?>> map`
- `MetricProvider metricProvider`
- `MetricResults metricResults`
- `String name`
- `Path path`
- `return path`
- `Path path`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `return this`
- `return this`
- `return this`
- `throw throwable`
- `BsonValue value`
- `R value`
- `BufferedWriter writer`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `apply(t)`
- **ctor** `apply(t)`
- **ctor** `apply(value)`
- **ctor** `asDocument()`
- **method** `new BsonDocument()`
- **method** `new BsonDocumentCodec()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **method** `return createDatePath(dir, null, ext)`
- **method** `return createDatePath(path, prefix, ext)`
- **method** `Path createDatePath(@Nonnull Path dir, @Nullable String prefix, @Nullable String suffix)`  
  _static_
- **ctor** `createDumpPath(".dump.json")`
- **method** `Path createDumpPath(@Nullable String ext)`  
  _static_
- **method** `Path createDumpPath(@Nonnull Path dir, @Nullable String ext)`  
  _static_
- **method** `Path createDumpPath(@Nullable String prefix, @Nullable String ext)`  
  _static_
- **method** `T decode(BsonValue bsonValue, ExtraInfo extraInfo)`  
  _public_
- **method** `BsonValue dumpToBson(T t)`  
  _public_
- **ctor** `dumpToBson(t)`
- **method** `Path dumpToJson(T t)`  
  _public_
- **ctor** `dumpToJson(path, t)`
- **method** `void dumpToJson(@Nonnull Path path, T t)`  
  _public_
- **method** `BsonValue encode(T t, ExtraInfo extraInfo)`  
  _public_
- **ctor** `encode(t, extraInfo)`
- **method** `BsonValue encode(T t, ExtraInfo extraInfo)`  
  _public_
- **ctor** `encode(null, extraInfo)`
- **ctor** `encode(value, extraInfo)`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `get("dumps", new String[0])`
- **method** `Codec<R> getCodec(R value)`  
  _public_
- **ctor** `getKey()`
- **ctor** `if(this.appendFunc != null)`
- **ctor** `if(metricProvider != null)`
- **ctor** `if(suffix != null)`
- **ctor** `if(this.func == null)`
- **method** `new IllegalArgumentException("Metric already registered: " + id)`
- **method** `new IllegalArgumentException("Metric already registered: " + id)`
- **method** `new IllegalArgumentException("Metric already registered: " + id)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **method** `public Metric(@Nullable Function<T, R> func, @Nullable Codec<R> codec)`
- **method** `public Metric(@Nullable Function<T, R> func, @Nullable Function<R, MetricsRegistry<R>> codecFunc)`
- **method** `public MetricsRegistry()`
- **method** `public MetricsRegistry(Function<T, MetricProvider> appendFunc)`
- **ctor** `newBufferedWriter(path, new java.nio.file.OpenOption[0])`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **ctor** `put(key, value)`
- **ctor** `readLock()`
- **method** `MetricsRegistry<T> register(String id, MetricsRegistry<Void> metricsRegistry)`  
  _public_
- **method** `MetricsRegistry<T> register(String id, Function<T, R> func, Codec<R> codec)`
- **method** `MetricsRegistry<T> register(String id, @Nonnull Function<T, R> func)`
- **method** `MetricsRegistry<T> register(String id, Function<T, R> func, Function<R, MetricsRegistry<R>> codecFunc)`
- **ctor** `resolve(name)`
- **ctor** `resolve(name + "_" + name + i++)`
- **ctor** `resolve(name + "_" + name)`
- **method** `new StampedLock()`
- **ctor** `toMetricResults()`
- **method** `MetricResults toMetricResults(T t)`  
  _public_
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **method** `new UnsupportedOperationException("Not implemented")`
- **method** `new UnsupportedOperationException("Not implemented")`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

### class `Metric`

```java
static class Metric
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


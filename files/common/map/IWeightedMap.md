# common/map/IWeightedMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/map/IWeightedMap.java`
- **Package:** `com.hypixel.hytale.common.map`

## Imports

- `com.hypixel.hytale.function.function.BiDoubleToDoubleFunction`
- `com.hypixel.hytale.function.function.BiIntToDoubleFunction`
- `com.hypixel.hytale.function.function.BiLongToDoubleFunction`
- `java.util.function.Consumer`
- `java.util.function.DoubleSupplier`
- `java.util.function.Function`
- `java.util.function.IntFunction`
- `java.util.function.ObjDoubleConsumer`
- `java.util.Random`
- `javax.annotation.Nullable`

## Types

### interface `IWeightedMap`

```java
public interface IWeightedMap
```

#### Methods / Constructors

- **method** `double apply(int param1Int1, int param1Int2, int param1Int3, T param1T)`
- **method** `boolean contains(T paramT)`
- **method** `void forEach(Consumer<T> paramConsumer)`
- **method** `void forEachEntry(ObjDoubleConsumer<T> paramObjDoubleConsumer)`
- **method** `T get(double paramDouble)`
- **method** `T get(DoubleSupplier paramDoubleSupplier)`
- **method** `T get(Random paramRandom)`
- **method** `T get(int paramInt1, int paramInt2, BiIntToDoubleFunction paramBiIntToDoubleFunction)`
- **method** `T get(long paramLong1, long paramLong2, BiLongToDoubleFunction paramBiLongToDoubleFunction)`
- **method** `T get(double paramDouble1, double paramDouble2, BiDoubleToDoubleFunction paramBiDoubleToDoubleFunction)`
- **method** `T get(int paramInt1, int paramInt2, int paramInt3, SeedCoordinateFunction<K> paramSeedCoordinateFunction, K paramK)`
- **method** `T[] internalKeys()`
- **method** `IWeightedMap<K> resolveKeys(Function<T, K> paramFunction, IntFunction<K[]> paramIntFunction)`
- **method** `int size()`
- **method** `T[] toArray()`

### Interface `public`

```java
Interface public
```

#### Methods / Constructors

- **method** `double apply(int param1Int1, int param1Int2, int param1Int3, T param1T)`


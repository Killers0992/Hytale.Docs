# common/map/WeightedMap$SingletonWeightedMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/map/WeightedMap$SingletonWeightedMap.java`

## Types

### class `SingletonWeightedMap`

```java
class SingletonWeightedMap implements IWeightedMap<T> /* */
```

#### Fields

- `K[] array`
- `T key`  
  _final_
- `T[] keys`  
  _final_

#### Methods / Constructors

- **ctor** `accept(this.key)`
- **ctor** `accept(this.key, 1.0D)`
- **ctor** `apply(1)`
- **ctor** `apply(this.key)`
- **method** `boolean contains(@Nullable T obj)`  
  _public_
- **ctor** `copyOf(this.keys, this.keys.length)`
- **method** `void forEach(@Nonnull Consumer<T> consumer)`  
  _public_
- **method** `void forEachEntry(@Nonnull ObjDoubleConsumer<T> consumer)`  
  _public_
- **method** `T get(double value)`  
  _public_
- **method** `T get(DoubleSupplier supplier)`  
  _public_
- **method** `T get(Random random)`  
  _public_
- **method** `T get(int x, int z, BiIntToDoubleFunction supplier)`  
  _public_
- **method** `T get(long x, long z, BiLongToDoubleFunction supplier)`  
  _public_
- **method** `T get(double x, double z, BiDoubleToDoubleFunction supplier)`  
  _public_
- **method** `T get(int seed, int x, int z, IWeightedMap.SeedCoordinateFunction<K> supplier, K k)`
- **method** `T[] internalKeys()`  
  _public_
- **method** `IWeightedMap<K> resolveKeys(@Nonnull Function<T, K> mapper, @Nonnull IntFunction<K[]> arraySupplier)`
- **method** `private SingletonWeightedMap(@Nonnull T[] keys)`
- **method** `int size()`  
  _public_
- **method** `T[] toArray()`  
  _public_
- **method** `String toString()`  
  _public_


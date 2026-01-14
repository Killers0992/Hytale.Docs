# common/map/WeightedMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/map/WeightedMap.java`

## Types

### class `WeightedMap`

```java
public class WeightedMap implements IWeightedMap<T>
```

#### Fields

- `int allocated`
- `K[] array`
- `K[] array`
- `T[] emptyKeys`  
  _final_
- `double EPSILON`  
  _final_
- `int i`
- `int i`
- `int i`
- `T key`  
  _final_
- `T[] keys`  
  _final_
- `T[] keys`  
  _final_
- `T[] keys`  
  _private_
- `Set<T> keySet`  
  _final_
- `int minCapacity`
- `int newLength`
- `return null`
- `double ONE_MINUS_EPSILON`  
  _final_
- `int size`  
  _private_
- `double sum`  
  _final_
- `double sum`
- `return this`
- `return this`
- `return this`
- `return this`
- `double[] values`  
  _final_
- `double[] values`  
  _private_
- `double weightPercentSum`

#### Methods / Constructors

- **ctor** `accept(o)`
- **ctor** `accept(this.keys[i], this.values[i])`
- **ctor** `accept(this.key)`
- **ctor** `accept(this.key, 1.0D)`
- **ctor** `addAll(this.keySet, keys)`
- **ctor** `allocated()`
- **method** `int allocated()`  
  _private_
- **ctor** `apply(this.keys.length)`
- **ctor** `apply(this.keys[i])`
- **ctor** `apply(1)`
- **ctor** `apply(this.key)`
- **method** `IWeightedMap<T> build()`  
  _public_
- **method** `Builder<T> builder(T[] emptyKeys)`
- **method** `private Builder(T[] emptyKeys)`
- **method** `void clear()`  
  _public_
- **method** `boolean contains(T obj)`  
  _public_
- **ctor** `contains(obj)`
- **method** `boolean contains(@Nullable T obj)`  
  _public_
- **ctor** `copyOf(this.keys, this.keys.length)`
- **ctor** `copyOf(this.keys, this.keys.length)`
- **ctor** `copyOf(this.keys, newLength)`
- **ctor** `copyOf(this.values, newLength)`
- **ctor** `ensureCapacity(arr.length)`
- **ctor** `ensureCapacity(1)`
- **method** `void ensureCapacity(int toAdd)`  
  _public_
- **ctor** `for(int i = 0; i < this.keys.length; i++)`
- **ctor** `for(T o : this.keys)`
- **ctor** `for(int i = 0; i < this.keys.length; i++)`
- **ctor** `for(int i = 0; i < this.keys.length; i++)`
- **ctor** `for(T t : arr)`
- **ctor** `for(double value : this.values)`
- **method** `void forEach(@Nonnull Consumer<T> consumer)`  
  _public_
- **method** `void forEach(@Nonnull Consumer<T> consumer)`  
  _public_
- **method** `void forEachEntry(@Nonnull ObjDoubleConsumer<T> consumer)`  
  _public_
- **method** `void forEachEntry(@Nonnull ObjDoubleConsumer<T> consumer)`  
  _public_
- **ctor** `forEachEntry(this::insert)`
- **method** `T get(double value)`  
  _public_
- **method** `T get(@Nonnull DoubleSupplier supplier)`  
  _public_
- **method** `T get(@Nonnull Random random)`  
  _public_
- **method** `T get(int x, int z, @Nonnull BiIntToDoubleFunction supplier)`  
  _public_
- **method** `T get(long x, long z, @Nonnull BiLongToDoubleFunction supplier)`  
  _public_
- **method** `T get(double x, double z, @Nonnull BiDoubleToDoubleFunction supplier)`  
  _public_
- **method** `T get(int seed, int x, int z, @Nonnull IWeightedMap.SeedCoordinateFunction<K> supplier, K k)`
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
- **ctor** `if(map != null)`
- **ctor** `if(minCapacity > allocated)`
- **ctor** `if(this.keys.length == 0 || this.keys.length == 1)`
- **ctor** `insert(obj, weight)`
- **method** `void insert(T key, double value)`  
  _private_
- **method** `T[] internalKeys()`  
  _public_
- **method** `T[] internalKeys()`  
  _public_
- **method** `Builder<T> put(T obj, double weight)`  
  _public_
- **method** `Builder<T> putAll(@Nullable IWeightedMap<T> map)`  
  _public_
- **method** `Builder<T> putAll(@Nullable T[] arr, @Nonnull ToDoubleFunction<T> weight)`  
  _public_
- **ctor** `resize(newLength)`
- **method** `void resize(int newLength)`  
  _private_
- **ctor** `resize(this.size)`
- **method** `IWeightedMap<K> resolveKeys(@Nonnull Function<T, K> mapper, @Nonnull IntFunction<K[]> arraySupplier)`
- **method** `IWeightedMap<K> resolveKeys(@Nonnull Function<T, K> mapper, @Nonnull IntFunction<K[]> arraySupplier)`
- **method** `private SingletonWeightedMap(@Nonnull T[] keys)`
- **method** `int size()`  
  _public_
- **method** `int size()`  
  _public_
- **method** `int size()`  
  _public_
- **method** `T[] toArray()`  
  _public_
- **method** `T[] toArray()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `private WeightedMap(@Nonnull T[] keys, double[] values, double sum)`

### class `SingletonWeightedMap`

```java
static class SingletonWeightedMap implements IWeightedMap<T>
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

### class `Builder`

```java
static class Builder
```

#### Fields

- `int allocated`
- `T[] emptyKeys`  
  _final_
- `T[] keys`  
  _private_
- `int minCapacity`
- `int newLength`
- `int size`  
  _private_
- `double sum`
- `return this`
- `return this`
- `return this`
- `return this`
- `double[] values`  
  _private_

#### Methods / Constructors

- **ctor** `allocated()`
- **method** `int allocated()`  
  _private_
- **method** `IWeightedMap<T> build()`  
  _public_
- **method** `private Builder(T[] emptyKeys)`
- **method** `void clear()`  
  _public_
- **ctor** `copyOf(this.keys, newLength)`
- **ctor** `copyOf(this.values, newLength)`
- **ctor** `ensureCapacity(arr.length)`
- **ctor** `ensureCapacity(1)`
- **method** `void ensureCapacity(int toAdd)`  
  _public_
- **ctor** `for(T t : arr)`
- **ctor** `for(double value : this.values)`
- **ctor** `forEachEntry(this::insert)`
- **ctor** `if(map != null)`
- **ctor** `if(minCapacity > allocated)`
- **ctor** `if(this.keys.length == 0 || this.keys.length == 1)`
- **ctor** `insert(obj, weight)`
- **method** `void insert(T key, double value)`  
  _private_
- **method** `Builder<T> put(T obj, double weight)`  
  _public_
- **method** `Builder<T> putAll(@Nullable IWeightedMap<T> map)`  
  _public_
- **method** `Builder<T> putAll(@Nullable T[] arr, @Nonnull ToDoubleFunction<T> weight)`  
  _public_
- **ctor** `resize(newLength)`
- **method** `void resize(int newLength)`  
  _private_
- **ctor** `resize(this.size)`
- **method** `int size()`  
  _public_


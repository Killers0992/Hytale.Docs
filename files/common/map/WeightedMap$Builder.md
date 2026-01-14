# common/map/WeightedMap$Builder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/map/WeightedMap$Builder.java`

## Types

### class `Builder`

```java
public class Builder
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


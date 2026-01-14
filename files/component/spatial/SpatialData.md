# component/spatial/SpatialData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/spatial/SpatialData.java`

## Types

### class `SpatialData`

```java
public class SpatialData
```

#### Fields

- `T[] data`  
  _private_
- `Vector3d[] EMPTY_VECTOR_ARRAY`  
  _final_
- `int i`
- `int i`
- `int i`
- `int index`
- `int index`
- `int[] indexes`  
  _private_
- `double maxX`
- `double minX`
- `long[] moroton`  
  _private_
- `int newLength`
- `< newLength`
- `int newLength`
- `< newLength`
- `int newSize`
- `int size`  
  _private_
- `Vector3d v`
- `Vector3d v`
- `Vector3d v1`
- `Vector3d v2`
- `Vector3d[] vectors`  
  _private_
- `int xComp`
- `return xComp`
- `int zComp`

#### Methods / Constructors

- **method** `void add(@Nonnull Vector3d vector, @Nonnull T value)`  
  _public_
- **method** `void addCapacity(int additionalSize)`  
  _public_
- **method** `void append(@Nonnull Vector3d vector, @Nonnull T value)`  
  _public_
- **ctor** `assign(vector)`
- **ctor** `assign(vector)`
- **method** `void clear()`  
  _public_
- **ctor** `compare(v1.x, v2.x)`
- **ctor** `compare(v1.z, v2.z)`
- **ctor** `compare(v1.y, v2.y)`
- **ctor** `copyOf(this.indexes, newLength)`
- **ctor** `copyOf(this.vectors, newLength)`
- **ctor** `copyOf(this.data, newLength)`
- **ctor** `copyOf(this.indexes, newLength)`
- **ctor** `copyOf(this.vectors, newLength)`
- **ctor** `copyOf(this.data, newLength)`
- **ctor** `emptyArray()`
- **ctor** `for(int i = this.size; i < newLength; i++)`
- **ctor** `for(int i = this.size; i < newLength; i++)`
- **ctor** `for(i = 0; i < this.size; i++)`
- **ctor** `for(i = 0; i < this.size; i++)`
- **method** `T getData(int i)`  
  _public_
- **method** `int getSortedIndex(int i)`  
  _public_
- **method** `Vector3d getVector(int i)`  
  _public_
- **ctor** `grow(this.size)`
- **ctor** `grow(newSize)`
- **ctor** `if(this.vectors.length < this.size + 1)`
- **ctor** `if(this.vectors.length < newSize)`
- **ctor** `if(xComp != 0)`
- **ctor** `requireNonNull(value)`
- **ctor** `requireNonNull(value)`
- **method** `int size()`  
  _public_
- **method** `void sort()`  
  _public_
- **method** `void sortMorton()`  
  _public_
- **method** `new Vector3d()`
- **method** `new Vector3d()`


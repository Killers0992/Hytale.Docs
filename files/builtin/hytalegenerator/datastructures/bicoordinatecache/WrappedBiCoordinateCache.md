# builtin/hytalegenerator/datastructures/bicoordinatecache/WrappedBiCoordinateCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/datastructures/bicoordinatecache/WrappedBiCoordinateCache.java`

## Types

### class `WrappedBiCoordinateCache`

```java
public class WrappedBiCoordinateCache implements BiCoordinateCache<T> /* */
```

#### Fields

- `boolean[][] populated`  
  _final_
- `int size`  
  _private_
- `int sizeX`  
  _final_
- `int sizeZ`  
  _final_
- `return value`
- `T[][] values`  
  _final_
- `int x`
- `int z`

#### Methods / Constructors

- **method** `void flush(int x, int z)`  
  _public_
- **method** `void flush()`  
  _public_
- **ctor** `for(int x = 0; x < this.sizeX; x++)`
- **ctor** `for(int z = 0; z < this.sizeZ; z++)`
- **method** `T get(int x, int z)`  
  _public_
- **ctor** `if(x < 0)`
- **ctor** `if(z < 0)`
- **method** `new IllegalArgumentException("negative size")`
- **method** `new IllegalStateException("accessing coordinates that are not cached: " + x + " " + z)`
- **method** `boolean isCached(int x, int z)`  
  _public_
- **method** `int localXFrom(int x)`  
  _public_
- **ctor** `localXFrom(x)`
- **ctor** `localXFrom(x)`
- **ctor** `localXFrom(x)`
- **method** `int localZFrom(int z)`  
  _public_
- **ctor** `localZFrom(z)`
- **ctor** `localZFrom(z)`
- **ctor** `localZFrom(z)`
- **method** `T save(int x, int z, T value)`  
  _public_
- **method** `int size()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `public WrappedBiCoordinateCache(int sizeX, int sizeZ)`


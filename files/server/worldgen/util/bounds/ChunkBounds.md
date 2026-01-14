# server/worldgen/util/bounds/ChunkBounds.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/bounds/ChunkBounds.java`

## Types

### class `ChunkBounds`

```java
public class ChunkBounds implements IChunkBounds
```

#### Fields

- `int maxX`  
  _protected_
- `int maxZ`  
  _protected_
- `int minX`  
  _protected_
- `int minZ`  
  _protected_

#### Methods / Constructors

- **ctor** `ceil(this.maxX + x)`
- **ctor** `ceil(this.maxZ + z)`
- **method** `public ChunkBounds()`
- **method** `public ChunkBounds(@Nonnull IChunkBounds bounds)`
- **method** `public ChunkBounds(int minX, int minZ, int maxX, int maxZ)`
- **method** `public ChunkBounds(int x, int z)`
- **method** `void expandNegative(int x, int z)`  
  _public_
- **method** `void expandNegative(double x, double z)`  
  _public_
- **method** `void expandPositive(int x, int z)`  
  _public_
- **method** `void expandPositive(double x, double z)`  
  _public_
- **ctor** `floor(this.minX + x)`
- **ctor** `floor(this.minZ + z)`
- **method** `int getHighBoundX()`  
  _public_
- **ctor** `getHighBoundX()`
- **method** `int getHighBoundZ()`  
  _public_
- **ctor** `getHighBoundZ()`
- **method** `int getLowBoundX()`  
  _public_
- **ctor** `getLowBoundX()`
- **method** `int getLowBoundZ()`  
  _public_
- **ctor** `getLowBoundZ()`
- **ctor** `if(this.minX > x)`
- **method** `else if(this.maxX < x)`
- **ctor** `if(this.minZ > z)`
- **method** `else if(this.maxZ < z)`
- **method** `void include(int minX, int minZ, int maxX, int maxZ)`  
  _public_
- **method** `void include(int x, int z)`  
  _public_
- **method** `void include(@Nonnull IChunkBounds box)`  
  _public_
- **ctor** `this(2147483647, 2147483647, -2147483648, -2147483648)`
- **method** `String toString()`  
  _public_


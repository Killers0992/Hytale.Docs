# server/worldgen/util/bounds/WorldBounds.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/bounds/WorldBounds.java`

## Types

### class `WorldBounds`

```java
public class WorldBounds extends ChunkBounds implements IWorldBounds
```

#### Fields

- `int maxY`  
  _protected_
- `int minY`  
  _protected_
- `IWorldBounds worldBounds`

#### Methods / Constructors

- **ctor** `ceil(this.maxY + y)`
- **method** `void expandNegative(double x, double y, double z)`  
  _public_
- **ctor** `expandNegative(x, z)`
- **method** `void expandPositive(double x, double y, double z)`  
  _public_
- **ctor** `expandPositive(x, z)`
- **ctor** `floor(this.minY + y)`
- **ctor** `getHighBoundY()`
- **method** `int getHighBoundY()`  
  _public_
- **ctor** `getHighBoundY()`
- **ctor** `getLowBoundY()`
- **method** `int getLowBoundY()`  
  _public_
- **ctor** `getLowBoundY()`
- **ctor** `if(bounds instanceof IWorldBounds)`
- **method** `void include(@Nonnull IChunkBounds bounds)`  
  _public_
- **ctor** `include(bounds)`
- **ctor** `super(bounds)`
- **ctor** `super(minX, minZ, maxX, maxZ)`
- **ctor** `super(x, z)`
- **method** `public WorldBounds()`
- **method** `public WorldBounds(@Nonnull IWorldBounds bounds)`
- **method** `public WorldBounds(int minX, int minY, int minZ, int maxX, int maxY, int maxZ)`
- **method** `public WorldBounds(int x, int y, int z)`


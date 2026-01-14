# server/worldgen/loader/WorldGenPrefabSupplier.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/WorldGenPrefabSupplier.java`

## Types

### class `WorldGenPrefabSupplier`

```java
public class WorldGenPrefabSupplier implements PrefabSupplier
```

#### Fields

- `ChunkBounds bounds`  
  _private_
- `return bounds`
- `return bounds`
- `IPrefabBuffer childPrefab`
- `PrefabRotation childRotation`
- `int childX`
- `int childZ`
- `WorldGenPrefabSupplier[] EMPTY_ARRAY`  
  _final_
- `return false`
- `WorldGenPrefabLoader loader`  
  _final_
- `int maxX`
- `int maxZ`
- `int minX`
- `int minZ`
- `Path path`  
  _final_
- `String prefabKey`  
  _final_
- `String prefabName`  
  _private_
- `WorldGenPrefabSupplier that`
- `return true`

#### Methods / Constructors

- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(that.path)`
- **method** `IPrefabBuffer get()`  
  _public_
- **ctor** `get(this)`
- **ctor** `get()`
- **method** `IChunkBounds getBounds(@Nonnull IPrefabBuffer buffer)`  
  _public_
- **method** `ChunkBounds getBounds(int depth, int x, int z, @Nonnull IPrefabBuffer prefab, @Nonnull PrefabRotation rotation, @Nonnull ChunkBounds bounds)`  
  _private_
- **ctor** `getBounds(depth + 1, childX, childZ, childPrefab, childRotation, bounds)`
- **method** `WorldGenPrefabLoader getLoader()`  
  _public_
- **ctor** `getMaxX(rotation)`
- **ctor** `getMaxZ(rotation)`
- **ctor** `getMinX(rotation)`
- **ctor** `getMinZ(rotation)`
- **method** `String getName()`  
  _public_
- **method** `Path getPath()`  
  _public_
- **method** `String getPrefabName()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `if(this.bounds == null)`
- **ctor** `include(minX, minZ, maxX, maxZ)`
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **method** `public WorldGenPrefabSupplier(WorldGenPrefabLoader loader, String prefabKey, Path path)`


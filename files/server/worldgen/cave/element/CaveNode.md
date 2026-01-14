# server/worldgen/cave/element/CaveNode.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/element/CaveNode.java`

## Types

### class `CaveNode`

```java
public class CaveNode implements CaveElement /* */
```

#### Fields

- `WorldBounds bounds`  
  _final_
- `CaveNodeType caveNodeType`  
  _final_
- `CavePrefab[] cavePrefabs`  
  _private_
- `int highX`
- `int highZ`
- `int lowZ`
- `float pitch`  
  _final_
- `List<CavePrefab> rawCavePrefabs`  
  _private_
- `int seedOffset`  
  _final_
- `CaveNodeShape shape`  
  _final_
- `int x`
- `float yaw`  
  _final_
- `int z`

#### Methods / Constructors

- **ctor** `add(prefab)`
- **method** `void addPrefab(@Nonnull CavePrefab prefab)`  
  _public_
- **method** `public CaveNode(int seedOffset, CaveNodeType caveNodeType, @Nonnull CaveNodeShape shape, float yaw, float pitch)`
- **method** `void compile()`  
  _public_
- **ctor** `for(int x = this.bounds.getLowChunkX()`
- **ctor** `for(int z = lowZ; z <= highZ; z++)`
- **method** `void forEachChunk(@Nonnull LongConsumer consumer)`  
  _public_
- **method** `IWorldBounds getBounds()`  
  _public_
- **method** `CaveNodeType getCaveNodeType()`  
  _public_
- **method** `CavePrefab[] getCavePrefabs()`  
  _public_
- **method** `int getCeilingPosition(int seed, double x, double z)`  
  _public_
- **method** `Vector3d getEnd()`  
  _public_
- **ctor** `getEnd()`
- **method** `int getFloorPosition(int seed, double x, double z)`  
  _public_
- **ctor** `getHighChunkX()`
- **ctor** `getHighChunkZ()`
- **ctor** `getLowChunkZ()`
- **method** `float getPitch()`  
  _public_
- **method** `int getSeedOffset()`  
  _public_
- **method** `CaveNodeShape getShape()`  
  _public_
- **method** `float getYaw()`  
  _public_
- **ctor** `toArray(x$0 -> new CavePrefab[x$0])`
- **method** `String toString()`  
  _public_


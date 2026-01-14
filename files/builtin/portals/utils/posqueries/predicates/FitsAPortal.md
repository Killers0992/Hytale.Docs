# builtin/portals/utils/posqueries/predicates/FitsAPortal.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/utils/posqueries/predicates/FitsAPortal.java`

## Types

### class `FitsAPortal`

```java
public class FitsAPortal implements PositionPredicate
```

#### Fields

- `BlockChunk blockChunkComponent`
- `int blockId`
- `BlockSection blockSection`
- `BlockType blockType`
- `WorldChunk chunk`
- `ChunkColumn chunkColumnComponent`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreAccessor`
- `return false`
- `return false`
- `return false`
- `int fluidId`
- `Vector3i rel`
- `int[] THREES`  
  _final_
- `return true`
- `BlockMaterial wanted`
- `int y`

#### Methods / Constructors

- **ctor** `add(x, y, z)`
- **method** `return check(world, point)`
- **method** `boolean check(World world, Vector3d point)`  
  _static_
- **ctor** `for(int x : THREES)`
- **ctor** `for(int z : THREES)`
- **ctor** `for(int y = -1; y <= 3; y++)`
- **ctor** `get(rel.x, rel.y, rel.z)`
- **ctor** `getAsset(blockId)`
- **ctor** `getChunkStore()`
- **ctor** `getReference()`
- **ctor** `getSectionAtBlockY(rel.y)`
- **ctor** `getStore()`
- **ctor** `if(fluidId != 0)`
- **ctor** `if(blockType == null)`
- **method** `boolean test(World world, Vector3d point)`  
  _public_


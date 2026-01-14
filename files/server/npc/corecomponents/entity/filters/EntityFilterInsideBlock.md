# server/npc/corecomponents/entity/filters/EntityFilterInsideBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterInsideBlock.java`

## Types

### class `EntityFilterInsideBlock`

```java
public class EntityFilterInsideBlock extends EntityFilterBase
```

#### Fields

- `BlockChunk> BLOCK_CHUNK_COMPONENT_TYPE`
- `BlockChunk blockChunk`  
  _protected_
- `int blockId`
- `int blockSet`  
  _final_
- `BoundingBox> BOUNDING_BOX_COMPONENT_TYPE`
- `Box boundingBox`
- `long chunkIndex`  
  _protected_
- `BlockSection chunkSection`  
  _protected_
- `int chunkSectionIndex`  
  _protected_
- `ChunkStore chunkStore`  
  _protected_
- `int COST`  
  _final_
- `return false`
- `long index`
- `boolean matches`  
  _protected_
- `Vector3d position`
- `int section`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`

#### Methods / Constructors

- **method** `boolean accept(int x, int y, int z, @Nonnull EntityFilterInsideBlock filter)`  
  _static_
- **ctor** `blockInSet(filter.blockSet, 0)`
- **ctor** `blockInSet(filter.blockSet, blockId)`
- **method** `int cost()`  
  _public_
- **method** `public EntityFilterInsideBlock(@Nonnull BuilderEntityFilterInsideBlock builder, @Nonnull BuilderSupport support)`
- **ctor** `forEachBlock(position.x, position.y, position.z, this, EntityFilterInsideBlock::accept)`
- **ctor** `get(x, y, z)`
- **ctor** `getBlockSet(support)`
- **ctor** `getBoundingBox()`
- **ctor** `getChunkComponent(index, BLOCK_CHUNK_COMPONENT_TYPE)`
- **ctor** `getChunkStore()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getPosition()`
- **ctor** `if(index != filter.chunkIndex)`
- **ctor** `if(section != filter.chunkSectionIndex)`
- **ctor** `if(filter.chunkSection == null)`
- **ctor** `indexChunkFromBlock(x, z)`
- **ctor** `indexSection(y)`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_


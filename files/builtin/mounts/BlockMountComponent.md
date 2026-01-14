# builtin/mounts/BlockMountComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/BlockMountComponent.java`

## Types

### class `BlockMountComponent`

```java
public class BlockMountComponent implements Component<ChunkStore>
```

#### Fields

- `Vector3i blockPos`  
  _private_
- `BlockMountPoint closestSeat`
- `return closestSeat`
- `double distSq`
- `Ref<EntityStore>> entitiesByMountPoint`
- `BlockType expectedBlockType`  
  _private_
- `int expectedRotation`  
  _private_
- `double minDistSq`
- `BlockMountPoint> mountPointByEntity`
- `BlockMountPoint seat`
- `BlockMountComponent seat`
- `return seat`
- `Vector3f seatInWorldSpace`
- `BlockMountType type`  
  _private_

#### Methods / Constructors

- **method** `public BlockMountComponent(BlockMountType type, Vector3i blockPos, BlockType expectedBlockType, int expectedRotation)`
- **method** `new BlockMountComponent()`
- **method** `public BlockMountComponent()`
- **ctor** `clean()`
- **method** `void clean()`  
  _private_
- **ctor** `clean()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `computeWorldSpacePosition(targetBlock)`
- **ctor** `distanceSquaredTo(seatInWorldSpace)`
- **method** `BlockMountPoint findAvailableSeat(@Nonnull Vector3i targetBlock, @Nonnull BlockMountPoint[] choices, @Nonnull Vector3f whereWasClicked)`  
  _public_
- **ctor** `for(BlockMountPoint choice : choices)`
- **ctor** `get(seatedEntity)`
- **ctor** `getBlockMountComponentType()`
- **method** `Vector3i getBlockPos()`  
  _public_
- **method** `BlockMountComponent> getComponentType()`
- **method** `BlockType getExpectedBlockType()`  
  _public_
- **method** `int getExpectedRotation()`  
  _public_
- **method** `BlockMountPoint getSeatBlockBySeatedEntity(Ref<EntityStore> seatedEntity)`  
  _public_
- **method** `Ref<EntityStore>> getSeatedEntities()`
- **method** `BlockMountType getType()`  
  _public_
- **ctor** `if(seat != null)`
- **ctor** `if(distSq < minDistSq)`
- **method** `boolean isDead()`  
  _public_
- **ctor** `isEmpty()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap(this.entitiesByMountPoint)`
- **method** `new Object2ObjectOpenHashMap(this.mountPointByEntity)`
- **ctor** `put(mountPoint, seatedEntity)`
- **ctor** `put(seatedEntity, mountPoint)`
- **method** `void putSeatedEntity(@Nonnull BlockMountPoint mountPoint, @Nonnull Ref<EntityStore> seatedEntity)`  
  _public_
- **ctor** `remove(seatedEntity)`
- **ctor** `remove(seat)`
- **method** `void removeSeatedEntity(@Nonnull Ref<EntityStore> seatedEntity)`  
  _public_
- **ctor** `values()`


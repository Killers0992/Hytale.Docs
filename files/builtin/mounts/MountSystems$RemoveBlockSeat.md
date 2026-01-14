# builtin/mounts/MountSystems$RemoveBlockSeat.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/MountSystems$RemoveBlockSeat.java`

## Types

### class `RemoveBlockSeat`

```java
public class RemoveBlockSeat extends RefSystem<ChunkStore> /* */
```

#### Fields

- `BlockMountComponent blockSeatComponent`
- `Ref<EntityStore>> dismounting`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `Ref<EntityStore> seated`
- `World world`

#### Methods / Constructors

- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = dismounting.iterator()`
- **ctor** `getComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `next()`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `removeSeatedEntity(seated)`


# server/core/universe/world/meta/BlockStateModule$ItemContainerStateRefSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/BlockStateModule$ItemContainerStateRefSystem.java`

## Types

### class `ItemContainerStateRefSystem`

```java
public class ItemContainerStateRefSystem extends RefSystem<ChunkStore> /* */
```

#### Fields

- `Query<ChunkStore> query`  
  _final_
- `return query`

#### Methods / Constructors

- **ctor** `getComponentType(ItemContainerState.class)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `markAsNeedRebuild()`
- **ctor** `markAsNeedRebuild()`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `String toString()`  
  _public_


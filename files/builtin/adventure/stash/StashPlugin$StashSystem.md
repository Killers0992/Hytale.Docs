# builtin/adventure/stash/StashPlugin$StashSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/stash/StashPlugin$StashSystem.java`

## Types

### class `StashSystem`

```java
class StashSystem extends RefSystem<ChunkStore> /* */
```

#### Fields

- `boolean clearContainerDropList`
- `ItemContainerState> componentType`
- `Set<Dependency<ChunkStore>> dependencies`  
  _final_
- `StashGameplayConfig stashGameplayConfig`
- `World world`

#### Methods / Constructors

- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `isClearContainerDropList()`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `public StashSystem(ComponentType<ChunkStore, ItemContainerState> componentType)`


# builtin/adventure/stash/StashPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/stash/StashPlugin.java`

## Types

### class `StashPlugin`

```java
public class StashPlugin extends JavaPlugin
```

#### Fields

- `boolean anySucceeded`
- `Vector3i blockPosition`
- `short capacity`
- `< capacity`
- `boolean clearContainerDropList`
- `ItemContainerState> componentType`
- `Set<Dependency<ChunkStore>> dependencies`  
  _final_
- `String droplist`
- `int idx`
- `ItemContainer itemContainer`
- `HytaleLogger LOGGER`  
  _final_
- `return null`
- `long positionHash`
- `Random rnd`
- `short s`
- `short slot`
- `ShortArrayList slots`
- `List<ItemStack> stacks`
- `StashGameplayConfig stashGameplayConfig`
- `ItemStackSlotTransaction transaction`
- `World world`

#### Methods / Constructors

- **ctor** `add(s)`
- **ctor** `forEnclosingClass()`
- **ctor** `getBlockPosition()`
- **ctor** `getCapacity()`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getDroplist()`
- **ctor** `getEmptyTransaction(true)`
- **ctor** `getItemContainer()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getRandomItemDrops(droplist)`
- **ctor** `getShort(idx)`
- **ctor** `getWorld()`
- **ctor** `hashCode()`
- **ctor** `if(clearDropList && anySucceeded)`
- **ctor** `isClearContainerDropList()`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `new Random(positionHash)`
- **ctor** `setDroplist(null)`
- **method** `void setup()`  
  _protected_
- **method** `new ShortArrayList(capacity)`
- **ctor** `size()`
- **method** `ListTransaction<ItemStackTransaction> stash(@Nonnull ItemContainerState containerState, boolean clearDropList)`  
  _static_
- **method** `public StashPlugin(@Nonnull JavaPluginInit init)`
- **method** `public StashSystem(ComponentType<ChunkStore, ItemContainerState> componentType)`
- **ctor** `super(init)`

### class `StashSystem`

```java
static class StashSystem extends RefSystem<ChunkStore>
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


# builtin/crafting/system/PlayerCraftingSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/system/PlayerCraftingSystems.java`

## Types

### class `PlayerCraftingSystems`

```java
public class PlayerCraftingSystems
```

#### Fields

- `CraftingManager craftingManager`
- `CraftingManager craftingManagerComponent`
- `CraftingManager> craftingManagerComponentType`
- `CraftingManager> craftingManagerComponentType`
- `Player player`
- `Player player`
- `Player> playerComponentType`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `World world`

#### Methods / Constructors

- **method** `public CraftingManagerAddSystem(ComponentType<EntityStore, CraftingManager> craftingManagerComponentType)`
- **ctor** `ensureComponent(this.craftingManagerComponentType)`
- **ctor** `getComponent(this.craftingManagerComponentType)`
- **ctor** `getComponent(this.playerComponentType)`
- **ctor** `getComponent(index, this.craftingManagerComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getWorld()`
- **ctor** `if(player == null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public PlayerCraftingSystem(ComponentType<EntityStore, CraftingManager> craftingManagerComponentType)`
- **ctor** `saveConfig(world, holder)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `new UnsupportedOperationException("Cannot have null player component during crafting system creation")`

### class `CraftingManagerAddSystem`

```java
static class CraftingManagerAddSystem extends HolderSystem<EntityStore>
```

#### Fields

- `CraftingManager craftingManager`
- `CraftingManager> craftingManagerComponentType`
- `Player player`
- `Player player`
- `Player> playerComponentType`
- `Ref<EntityStore> ref`
- `World world`

#### Methods / Constructors

- **method** `public CraftingManagerAddSystem(ComponentType<EntityStore, CraftingManager> craftingManagerComponentType)`
- **ctor** `ensureComponent(this.craftingManagerComponentType)`
- **ctor** `getComponent(this.craftingManagerComponentType)`
- **ctor** `getComponent(this.playerComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getWorld()`
- **ctor** `if(player == null)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `saveConfig(world, holder)`
- **method** `new UnsupportedOperationException("Cannot have null player component during crafting system creation")`

### class `PlayerCraftingSystem`

```java
static class PlayerCraftingSystem extends EntityTickingSystem<EntityStore>
```

#### Fields

- `CraftingManager craftingManagerComponent`
- `CraftingManager> craftingManagerComponentType`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `getComponent(index, this.craftingManagerComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `public PlayerCraftingSystem(ComponentType<EntityStore, CraftingManager> craftingManagerComponentType)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_


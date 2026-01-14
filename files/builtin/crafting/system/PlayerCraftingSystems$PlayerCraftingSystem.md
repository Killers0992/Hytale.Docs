# builtin/crafting/system/PlayerCraftingSystems$PlayerCraftingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/system/PlayerCraftingSystems$PlayerCraftingSystem.java`

## Types

### class `PlayerCraftingSystem`

```java
public class PlayerCraftingSystem extends EntityTickingSystem<EntityStore> /* */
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


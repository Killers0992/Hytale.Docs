# server/core/modules/entity/player/PlayerSendInventorySystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerSendInventorySystem.java`

## Types

### class `PlayerSendInventorySystem`

```java
public class PlayerSendInventorySystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Player> componentType`
- `Inventory inventory`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Query<EntityStore> query`  
  _final_
- `PlayerRef> refComponentType`

#### Methods / Constructors

- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.refComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getInventory()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `public PlayerSendInventorySystem(ComponentType<EntityStore, Player> componentType)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `updateWindows()`


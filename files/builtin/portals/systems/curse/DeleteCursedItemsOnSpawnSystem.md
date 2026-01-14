# builtin/portals/systems/curse/DeleteCursedItemsOnSpawnSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/systems/curse/DeleteCursedItemsOnSpawnSystem.java`

## Types

### class `DeleteCursedItemsOnSpawnSystem`

```java
public class DeleteCursedItemsOnSpawnSystem extends RefSystem<EntityStore>
```

#### Fields

- `Player player`
- `PortalWorld portalWorld`

#### Methods / Constructors

- **ctor** `deleteAll(player)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_


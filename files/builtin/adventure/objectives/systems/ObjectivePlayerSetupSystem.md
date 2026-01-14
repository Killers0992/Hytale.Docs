# builtin/adventure/objectives/systems/ObjectivePlayerSetupSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/systems/ObjectivePlayerSetupSystem.java`

## Types

### class `ObjectivePlayerSetupSystem`

```java
public class ObjectivePlayerSetupSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `Set<UUID> activeObjectiveUUIDs`
- `ObjectiveGameplayConfig config`
- `ObjectiveHistoryComponent> objectiveHistoryComponentType`
- `String objectiveLineId`
- `ObjectivePlugin objectiveModule`
- `PlayerWorldData perWorldData`
- `Player playerComponent`
- `Player> playerComponentType`
- `PlayerConfigData playerConfigData`
- `UUID playerUuid`
- `Query<EntityStore> query`  
  _final_
- `String> starterObjectiveLinePerWorld`
- `UUIDComponent uuidComponent`
- `UUIDComponent> uuidComponentType`
- `World world`
- `String worldName`

#### Methods / Constructors

- **ctor** `addPlayerToExistingObjective(store, playerUuid, objectiveUUID)`
- **ctor** `ensureComponent(ref, this.objectiveHistoryComponentType)`
- **ctor** `for(UUID objectiveUUID : activeObjectiveUUIDs)`
- **ctor** `get()`
- **ctor** `get(worldName)`
- **ctor** `getActiveObjectiveUUIDs()`
- **ctor** `getComponent(ref, this.playerComponentType)`
- **ctor** `getComponent(ref, this.uuidComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getName()`
- **ctor** `getPerWorldData(worldName)`
- **ctor** `getPlayerConfigData()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `if(activeObjectiveUUIDs != null)`
- **ctor** `if(starterObjectiveLinePerWorld != null)`
- **method** `public ObjectivePlayerSetupSystem(@Nonnull ComponentType<EntityStore, ObjectiveHistoryComponent> objectiveHistoryComponentType, @Nonnull ComponentType<EntityStore, Player> playerComponentType)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_


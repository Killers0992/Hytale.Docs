# builtin/adventure/objectives/task/GatherObjectiveTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/task/GatherObjectiveTask.java`

## Types

### class `GatherObjectiveTask`

```java
public class GatherObjectiveTask extends CountObjectiveTask
```

#### Fields

- `BlockTagOrItemIdField blockTypeOrSet`
- `BuilderCodec<GatherObjectiveTask> CODEC`  
  _final_
- `int count`
- `return count`
- `int countItem`
- `CombinedItemContainer inventory`
- `LivingEntity livingEntity`
- `return null`
- `Set<UUID> participatingPlayers`
- `Player playerComponent`
- `Ref<EntityStore> playerRef`
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `World refWorld`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `consumeTaskConditions(null, null, participatingPlayers)`
- **method** `int countObjectiveItemInInventories(@Nonnull Set<UUID> participatingPlayers, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _private_
- **ctor** `for(UUID playerUUID : participatingPlayers)`
- **method** `public GatherObjectiveTask(@Nonnull GatherObjectiveTaskAsset asset, int taskSetIndex, int taskIndex)`
- **method** `protected GatherObjectiveTask()`
- **method** `GatherObjectiveTaskAsset getAsset()`  
  _public_
- **ctor** `getAsset()`
- **ctor** `getBlockTagOrItemIdField()`
- **ctor** `getCombinedHotbarFirst()`
- **ctor** `getEntity()`
- **ctor** `getPlayer(playerUUID)`
- **ctor** `getPlayerUUIDs()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getWorld()`
- **method** `TransactionRecord[] setup0(@Nonnull Objective objective, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `wrap(this.eventRegistry)`


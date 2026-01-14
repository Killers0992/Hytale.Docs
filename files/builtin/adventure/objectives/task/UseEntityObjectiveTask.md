# builtin/adventure/objectives/task/UseEntityObjectiveTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/task/UseEntityObjectiveTask.java`

## Types

### class `UseEntityObjectiveTask`

```java
public class UseEntityObjectiveTask extends CountObjectiveTask /* */
```

#### Fields

- `BuilderCodec<UseEntityObjectiveTask> CODEC`  
  _final_
- `UseEntityObjectiveTaskAsset.DialogOptions dialogOptions`
- `return false`
- `Set<UUID> npcUUIDs`  
  _protected_
- `ObjectiveDataStore objectiveDataStore`
- `UUID objectiveUUID`
- `Player playerComponent`
- `String taskId`
- `return true`

#### Methods / Constructors

- **ctor** `addAll(useEntityObjectiveTask.npcUUIDs, uuids)`
- **ctor** `addEntityTaskForPlayer(playerUUID, taskId, objectiveUUID)`
- **ctor** `build()`
- **ctor** `clear()`
- **method** `UseEntityObjectiveTaskAsset getAsset()`  
  _public_
- **ctor** `getAsset()`
- **ctor** `getDialogOptions()`
- **ctor** `getObjectiveDataStore()`
- **ctor** `getObjectiveUUID()`
- **ctor** `getTaskId()`
- **ctor** `if(dialogOptions != null)`
- **method** `boolean increaseTaskCompletion(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, int qty, @Nonnull Objective objective, @Nonnull PlayerRef playerRef, UUID npcUUID)`  
  _public_
- **ctor** `increaseTaskCompletion(store, ref, qty, objective)`
- **method** `TransactionRecord[] setup0(@Nonnull Objective objective, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `public UseEntityObjectiveTask(@Nonnull UseEntityObjectiveTaskAsset asset, int taskSetIndex, int taskIndex)`
- **method** `protected UseEntityObjectiveTask()`


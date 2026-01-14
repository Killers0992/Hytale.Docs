# builtin/adventure/objectives/Objective.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/Objective.java`

## Types

### class `Objective`

```java
public class Objective implements NetworkSerializable<Objective> /* */
```

#### Fields

- `Set<UUID> activePlayerUUIDs`  
  _protected_
- `BuilderCodec<Objective> CODEC`  
  _final_
- `boolean completed`  
  _protected_
- `ObjectiveCompletionAsset[] completionHandlerAssets`
- `ObjectiveTask[] currentTasks`  
  _protected_
- `TaskSet currentTaskSet`
- `int currentTaskSetIndex`  
  _protected_
- `boolean dirty`  
  _protected_
- `UUID entityUUIDToFind`
- `return false`
- `return false`
- `return false`
- `boolean foundMatchingTask`
- `int i`
- `int i`
- `int i`
- `Message info`
- `return info`
- `Ref<EntityStore> markerEntityReference`
- `UUID markerUUID`  
  _protected_
- `ObjectiveTask newTask`
- `ObjectiveTask[] newTasks`
- `ObjectiveTask[] newTasks`
- `ObjectiveTask[] newTasks`
- `return newTasks`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `ObjectiveAsset objectiveAsset`
- `ObjectiveAsset objectiveAsset`
- `ObjectiveAsset objectiveAsset`
- `ObjectiveAsset objectiveAsset`
- `ObjectiveAsset objectiveAsset`
- `ObjectiveAsset objectiveAsset`
- `ObjectiveHistoryData objectiveHistoryData`  
  _protected_
- `String objectiveId`  
  _protected_
- `ItemStack objectiveItemStarter`  
  _protected_
- `ObjectiveLineAsset objectiveLineAsset`
- `ObjectiveLineHistoryData objectiveLineHistoryData`  
  _protected_
- `ObjectivePlugin objectiveModule`
- `ObjectivePlugin objectiveModule`
- `ObjectiveTask objectiveTask`
- `return objectiveTask`
- `UUID objectiveUUID`  
  _protected_
- `Objective packet`
- `return packet`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `Set<UUID> playerUUIDs`  
  _protected_
- `boolean previous`
- `return previous`
- `Store<EntityStore> store`
- `ObjectiveTaskAsset taskAsset`
- `ObjectiveTaskAsset[] taskAssets`
- `ObjectiveTaskAsset[] tasks`
- `TaskSet[] taskSets`
- `TaskSet[] taskSets`
- `TaskSet[] taskSets`
- `TransactionRecord[] taskTransactions`
- `TrackOrUpdateObjective trackObjectivePacket`
- `TransactionRecord[] transactionRecords`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `TrackOrUpdateObjective updatePacket`
- `World world`
- `World world`
- `UUID worldUUID`  
  _protected_

#### Methods / Constructors

- **ctor** `add(playerUUID)`
- **method** `void addActivePlayerUUID(UUID playerUUID)`  
  _public_
- **ctor** `addAll(objective.playerUUIDs, o)`
- **ctor** `assetChanged(this)`
- **ctor** `build()`
- **method** `void cancel()`  
  _public_
- **ctor** `cancel()`
- **ctor** `cancel()`
- **ctor** `cancel()`
- **ctor** `cancelReload(newTasks)`
- **method** `void cancelReload(@Nonnull ObjectiveTask[] newTasks)`  
  _private_
- **ctor** `checkPossibleAssetReload(reloadedAssets)`
- **method** `ObjectiveTaskAsset[] checkPossibleAssetReload(@Nonnull Map<String, ObjectiveAsset> reloadedAssets)`  
  _private_
- **method** `boolean checkTaskSetCompletion(@Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `checkTaskSetCompletion(store)`
- **ctor** `complete(store)`
- **method** `void complete(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean consumeDirty()`  
  _public_
- **ctor** `createTask(tasks[i], this.currentTaskSetIndex, i)`
- **ctor** `createTask(taskAsset, this.currentTaskSetIndex, i)`
- **ctor** `findMatchingObjectiveTask(taskAsset)`
- **method** `ObjectiveTask findMatchingObjectiveTask(@Nonnull ObjectiveTaskAsset taskAsset)`  
  _private_
- **ctor** `for(int i = 0; i < tasks.length; i++)`
- **ctor** `for(ObjectiveTask task : this.currentTasks)`
- **ctor** `for(ObjectiveTask taskSetup : this.currentTasks)`
- **ctor** `for(ObjectiveTask task : this.currentTasks)`
- **ctor** `for(ObjectiveCompletionAsset objectiveCompletionAsset : completionHandlerAssets)`
- **ctor** `for(ObjectiveTask currentTask : this.currentTasks)`
- **ctor** `for(ObjectiveTask currentTask : this.currentTasks)`
- **ctor** `for(ObjectiveTask task : this.currentTasks)`
- **ctor** `for(ObjectiveTask currentTask : this.currentTasks)`
- **ctor** `for(int i = 0; i < taskAssets.length; i++)`
- **ctor** `for(ObjectiveTask objectiveTask : this.currentTasks)`
- **ctor** `for(ObjectiveTask taskToRevert : newTasks)`
- **ctor** `for(ObjectiveTask objectiveTask : this.currentTasks)`
- **ctor** `for(ObjectiveTask newTask : newTasks)`
- **ctor** `for(UUID playerUUID : this.playerUUIDs)`
- **ctor** `for(UUID playerUUID : this.playerUUIDs)`
- **ctor** `for(UUID playerUUID : this.playerUUIDs)`
- **ctor** `for(int i = 0; i < this.currentTasks.length; i++)`
- **method** `void forEachParticipant(@Nonnull Consumer<Ref<EntityStore>> consumer)`  
  _public_
- **method** `void forEachParticipant(@Nonnull BiConsumer<Ref<EntityStore>, T> consumer, T meta)`
- **method** `void forEachParticipant(@Nonnull TriConsumer<Ref<EntityStore>, T, U> consumer, @Nonnull T t, @Nonnull U u)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get(this.objectiveId)`
- **method** `Set<UUID> getActivePlayerUUIDs()`  
  _public_
- **ctor** `getAsset(this.objectiveId)`
- **ctor** `getCompletionHandlers()`
- **method** `String getCurrentDescription()`  
  _public_
- **ctor** `getCurrentDescription()`
- **method** `ObjectiveTask[] getCurrentTasks()`  
  _public_
- **method** `int getCurrentTaskSetIndex()`  
  _public_
- **ctor** `getDescriptionKey()`
- **ctor** `getEntityRef(entityUUIDToFind)`
- **ctor** `getId()`
- **ctor** `getId()`
- **method** `UUID getMarkerUUID()`  
  _public_
- **method** `ObjectiveAsset getObjectiveAsset()`  
  _public_
- **method** `ObjectiveHistoryData getObjectiveHistoryData()`  
  _public_
- **method** `String getObjectiveId()`  
  _public_
- **method** `ItemStack getObjectiveItemStarter()`  
  _public_
- **method** `ObjectiveLineAsset getObjectiveLineAsset()`  
  _public_
- **ctor** `getObjectiveLineAsset()`
- **method** `ObjectiveLineHistoryData getObjectiveLineHistoryData()`  
  _public_
- **method** `UUID getObjectiveUUID()`  
  _public_
- **ctor** `getPlayer(playerUUID)`
- **ctor** `getPlayer(playerUUID)`
- **ctor** `getPlayer(playerUUID)`
- **method** `Set<UUID> getPlayerUUIDs()`  
  _public_
- **method** `Vector3d getPosition(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getStore()`
- **method** `Message getTaskInfoMessage()`  
  _public_
- **ctor** `getTasks()`
- **ctor** `getTasks()`
- **ctor** `getTaskSets()`
- **ctor** `getTaskSets()`
- **ctor** `getTaskSets()`
- **ctor** `getTitleKey()`
- **ctor** `getWorld(this.worldUUID)`
- **ctor** `getWorld()`
- **method** `UUID getWorldUUID()`  
  _public_
- **ctor** `if(this.currentTaskSetIndex >= taskSets.length)`
- **ctor** `if(this.currentTaskSetIndex < taskSets.length)`
- **ctor** `if(playerRefComponent != null)`
- **ctor** `if(playerRefComponent != null)`
- **ctor** `if(completionHandlerAssets != null)`
- **ctor** `if(newTasks == null)`
- **ctor** `if(this.objectiveLineHistoryData != null && objectiveLineAsset == null)`
- **ctor** `if(objectiveAsset == null)`
- **ctor** `if(this.currentTaskSetIndex > taskSets.length)`
- **ctor** `if(objectiveTask != null)`
- **ctor** `if(taskToRevert != null)`
- **ctor** `if(this.markerUUID != null)`
- **method** `boolean isCompleted()`  
  _public_
- **method** `boolean isDirty()`  
  _public_
- **ctor** `log("Current taskSet index is higher than total number of taskSets for objective %s", this.objectiveId)`
- **method** `void markDirty()`  
  _public_
- **ctor** `newKeySet()`
- **ctor** `next()`
- **method** `public Objective(@Nonnull ObjectiveAsset asset, @Nullable UUID objectiveUUID, @Nonnull Set<UUID> playerUUIDs, @Nonnull UUID worldUUID, @Nullable UUID markerUUID)`
- **method** `new Objective()`
- **method** `protected Objective()`
- **ctor** `objectiveCompleted(this, store)`
- **method** `void reloadObjectiveAsset(@Nonnull Map<String, ObjectiveAsset> reloadedAssets)`  
  _public_
- **ctor** `remove(playerUUID)`
- **method** `void removeActivePlayerUUID(UUID playerUUID)`  
  _public_
- **ctor** `revertRemovedTasks(newTasks)`
- **method** `void revertRemovedTasks(@Nonnull ObjectiveTask[] newTasks)`  
  _private_
- **ctor** `revertTransactionRecords()`
- **ctor** `revertTransactionRecords()`
- **ctor** `revertTransactionRecords()`
- **ctor** `revertTransactionRecords()`
- **ctor** `sendMessage(message)`
- **ctor** `sendMessage(message)`
- **ctor** `setAsset(taskAsset)`
- **method** `void setObjectiveItemStarter(@Nonnull ItemStack objectiveItemStarter)`  
  _public_
- **method** `void setObjectiveLineHistoryData(@Nullable ObjectiveLineHistoryData objectiveLineHistoryData)`  
  _public_
- **method** `boolean setup(@Nonnull Store<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setup(this, store)`
- **ctor** `setup(this, store)`
- **ctor** `setupAndUpdateTasks(taskAssets, store)`
- **method** `ObjectiveTask[] setupAndUpdateTasks(@Nonnull ObjectiveTaskAsset[] taskAssets, @Nonnull Store<EntityStore> store)`  
  _private_
- **method** `return setupCurrentTasks(componentAccessor)`
- **method** `boolean setupCurrentTasks(@Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `taskSetComplete(store)`
- **method** `void taskSetComplete(@Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `taskSetComplete(store)`
- **method** `Objective toPacket()`  
  _public_
- **ctor** `toPacket(this)`
- **method** `String toString()`  
  _public_
- **method** `void unload()`  
  _public_
- **ctor** `unloadTransactionRecords()`


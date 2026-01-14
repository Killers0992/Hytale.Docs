# builtin/adventure/objectives/task/ObjectiveTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/task/ObjectiveTask.java`

## Types

### class `ObjectiveTask`

```java
abstract class ObjectiveTask implements NetworkSerializer<Objective, ObjectiveTask>
```

#### Fields

- `ObjectiveTaskAsset asset`  
  _protected_
- `BuilderCodec<ObjectiveTask> BASE_CODEC`  
  _final_
- `CodecMapCodec<ObjectiveTask> CODEC`  
  _final_
- `boolean complete`  
  _protected_
- `EventRegistry eventRegistry`  
  _protected_
- `return false`
- `int i`
- `Vector3i mapMarkerPosition`
- `Vector3i[] mapMarkerPositions`
- `List<MapMarker> markers`  
  _protected_
- `int nonSerializedIndex`
- `TransactionRecord[] nonSerializedTransactionRecords`  
  _protected_
- `return null`
- `String objectiveUUIDString`
- `PlayerRef player`
- `Player playerComponent`
- `int serializedCount`
- `int serializedIndex`
- `TransactionRecord[] serializedTransactionRecords`  
  _protected_
- `TaskConditionAsset[] taskConditions`
- `TaskConditionAsset[] taskConditions`
- `int taskIndex`  
  _protected_
- `ObjectiveTask> taskRef`
- `int taskSetIndex`  
  _protected_
- `String transactionMessage`
- `TransactionRecord[] transactionRecords`
- `return transactionRecords`
- `return true`
- `return true`
- `Universe universe`
- `UpdateObjectiveTask updateObjectiveTaskPacket`
- `World world`

#### Methods / Constructors

- **ctor** `add(marker)`
- **ctor** `addAll(objectiveTask.markers, markers)`
- **method** `void addMarker(@Nonnull MapMarker marker)`  
  _public_
- **ctor** `addTaskRef(this.taskRef)`
- **method** `boolean areTaskConditionsFulfilled(@Nullable ComponentAccessor<EntityStore> componentAccessor, @Nullable Ref<EntityStore> ref, @Nullable Set<UUID> objectivePlayers)`  
  _public_
- **method** `void assetChanged(@Nonnull Objective objective)`  
  _public_
- **ctor** `build()`
- **method** `boolean checkCompletion()`  
  _abstract_
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `new CodecMapCodec("Type")`
- **method** `void complete(@Nonnull Objective objective, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `complete(objective, null)`
- **ctor** `completeAll(this.serializedTransactionRecords)`
- **ctor** `completeAll(this.nonSerializedTransactionRecords)`
- **ctor** `completeTransactionRecords()`
- **method** `void completeTransactionRecords()`  
  _public_
- **ctor** `consumeCondition(componentAccessor, ref, objectivePlayers)`
- **method** `void consumeTaskConditions(@Nullable ComponentAccessor<EntityStore> componentAccessor, @Nullable Ref<EntityStore> ref, @Nonnull Set<UUID> objectivePlayers)`  
  _public_
- **ctor** `for(MapMarker marker : this.markers)`
- **ctor** `for(int i = 0; i < mapMarkerPositions.length; i++)`
- **ctor** `for(TransactionRecord transactionRecord : transactionRecords)`
- **ctor** `for(TransactionRecord transactionRecord : transactionRecords)`
- **ctor** `for(TaskConditionAsset taskCondition : taskConditions)`
- **ctor** `for(TaskConditionAsset taskCondition : taskConditions)`
- **ctor** `get()`
- **method** `ObjectiveTaskAsset getAsset()`  
  _public_
- **method** `Message getInfoMessage(@Nonnull Objective objective)`  
  _public_
- **ctor** `getMapMarkers()`
- **method** `List<MapMarker> getMarkers()`  
  _public_
- **method** `TransactionRecord[] getNonSerializedTransactionRecords()`  
  _public_
- **ctor** `getPlayer(playerUUID)`
- **method** `TransactionRecord[] getSerializedTransactionRecords()`  
  _public_
- **ctor** `getTaskConditions()`
- **ctor** `getTaskConditions()`
- **ctor** `if(world == null)`
- **ctor** `if(mapMarkerPositions != null)`
- **ctor** `if(componentAccessor != null)`
- **ctor** `if(this.eventRegistry != null)`
- **method** `boolean isComplete()`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `public ObjectiveTask(@Nonnull ObjectiveTaskAsset asset, int taskSetIndex, int taskIndex)`
- **method** `protected ObjectiveTask()`
- **ctor** `registerTaskRef()`
- **method** `void registerTaskRef()`  
  _private_
- **ctor** `remove(marker)`
- **method** `void removeMarker(String id)`  
  _public_
- **ctor** `removeTaskRef(this.taskRef)`
- **ctor** `revertAll(this.serializedTransactionRecords)`
- **ctor** `revertAll(this.nonSerializedTransactionRecords)`
- **method** `void revertTransactionRecords()`  
  _public_
- **ctor** `sendMessage(message)`
- **method** `void sendUpdateObjectiveTaskPacket(@Nonnull Objective objective)`  
  _public_
- **method** `void setAsset(@Nonnull ObjectiveTaskAsset asset)`  
  _public_
- **method** `TransactionRecord[] setup(@Nonnull Objective objective, @Nonnull Store<EntityStore> store)`  
  _final_
- **ctor** `setup0(objective, world, store)`
- **method** `TransactionRecord[] setup0(@Nonnull Objective paramObjective, @Nonnull World paramWorld, @Nonnull Store<EntityStore> paramStore)`  
  _abstract_
- **ctor** `shutdown()`
- **ctor** `shutdownEventRegistry()`
- **ctor** `shutdownEventRegistry()`
- **ctor** `shutdownEventRegistry()`
- **method** `void shutdownEventRegistry()`  
  _private_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **ctor** `unloadAll(this.serializedTransactionRecords)`
- **ctor** `unloadAll(this.nonSerializedTransactionRecords)`
- **method** `void unloadTransactionRecords()`  
  _public_
- **method** `void unregisterTaskRef()`  
  _private_
- **ctor** `unregisterTaskRef()`
- **ctor** `unregisterTaskRef()`
- **ctor** `unregisterTaskRef()`

### Record `transactionRecord`

```java
Record transactionRecord
```

### Record `transactionRecord`

```java
Record transactionRecord
```


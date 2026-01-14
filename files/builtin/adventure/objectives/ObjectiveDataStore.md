# builtin/adventure/objectives/ObjectiveDataStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/ObjectiveDataStore.java`

## Types

### class `ObjectiveDataStore`

```java
public class ObjectiveDataStore
```

#### Fields

- `DataStore<Objective> dataStore`  
  _final_
- `Set<UUID>> entityObjectiveUUIDs`
- `Set<UUID>> entityObjectiveUUIDs`
- `Set<UUID>>> entityObjectiveUUIDsEntry`
- `Set<UUID>>> entityObjectiveUUIDsPerPlayer`
- `Set<UUID>>>> entityObjectiveUUIDsPerPlayerIterator`
- `return false`
- `HytaleLogger logger`  
  _final_
- `return null`
- `return null`
- `return null`
- `return null`
- `Objective objective`
- `return objective`
- `return objective`
- `Objective objective`
- `String objectiveId`
- `Objective> objectives`
- `Set<UUID> objectiveUUIDs`
- `Set<UUID> objectiveUUIDs`
- `ObjectiveTask>>> taskRefByType`
- `return true`

#### Methods / Constructors

- **ctor** `add(taskRef)`
- **ctor** `add(objectiveUUID)`
- **method** `void addEntityTaskForPlayer(UUID playerUUID, String taskId, UUID objectiveUUID)`  
  _public_
- **method** `boolean addObjective(UUID objectiveUUID, Objective objective)`  
  _public_
- **ctor** `addObjective(objectiveUUID, objective)`
- **method** `void addTaskRef(@Nonnull ObjectiveTaskRef<T> taskRef)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `get(objectiveUUID)`
- **ctor** `get(playerUUID)`
- **ctor** `get(taskClass)`
- **ctor** `get(taskId)`
- **ctor** `get(playerUUID)`
- **ctor** `get(taskId)`
- **ctor** `get(objectiveUUID)`
- **ctor** `get(objectiveUUID)`
- **method** `Set<UUID>> getEntityTasksForPlayer(UUID playerUUID)`
- **ctor** `getLogger()`
- **method** `Objective getObjective(UUID objectiveUUID)`  
  _public_
- **method** `Collection<Objective> getObjectiveCollection()`  
  _public_
- **ctor** `getObjectiveId()`
- **method** `Set<ObjectiveTaskRef<T>> getTaskRefsForType(Class<T> taskClass)`
- **ctor** `getValue()`
- **ctor** `if(objective == null)`
- **ctor** `iterator()`
- **method** `Objective loadObjective(@Nonnull UUID objectiveUUID, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `log("Failed removal of objective with UUID: %s", objectiveId)`
- **ctor** `log("Unable to load objective with UUID '%s'", objectiveUUID)`
- **ctor** `log("No objective saved with UUID '%s'", objectiveUUID)`
- **ctor** `log("Couldn't find objective '%s'. Skipping objective.", objectiveId)`
- **ctor** `log("A problem occurred while setting up the objective '%s'. Skipping objective.", objectiveId)`
- **ctor** `next()`
- **method** `public ObjectiveDataStore(@Nonnull DataStore<Objective> dataStore)`
- **method** `void registerTaskRef(Class<T> taskClass)`
- **ctor** `remove(taskRef)`
- **ctor** `remove(objectiveId)`
- **ctor** `remove(objectiveUUID)`
- **ctor** `remove(taskId)`
- **ctor** `remove()`
- **ctor** `remove(taskId)`
- **ctor** `remove(playerUUID)`
- **method** `void removeEntityTask(UUID objectiveUUID, String taskId)`  
  _public_
- **method** `void removeEntityTaskForPlayer(UUID objectiveUUID, String taskId, UUID playerUUID)`  
  _public_
- **method** `boolean removeFromDisk(String objectiveId)`  
  _public_
- **method** `void removeObjective(UUID objectiveUUID)`  
  _public_
- **method** `void removeTaskRef(@Nullable ObjectiveTaskRef<T> taskRef)`
- **ctor** `save(objectiveId, objective)`
- **method** `void saveToDisk(String objectiveId, @Nonnull Objective objective)`  
  _public_
- **method** `void saveToDiskAllObjectives()`  
  _public_
- **ctor** `unload()`
- **method** `void unloadObjective(UUID objectiveUUID)`  
  _public_
- **ctor** `values()`


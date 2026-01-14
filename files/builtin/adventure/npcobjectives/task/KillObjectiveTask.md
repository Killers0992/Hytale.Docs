# builtin/adventure/npcobjectives/task/KillObjectiveTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/npcobjectives/task/KillObjectiveTask.java`

## Types

### class `KillObjectiveTask`

```java
abstract class KillObjectiveTask extends CountObjectiveTask implements KillTask
```

#### Fields

- `Entity attackerEntity`
- `Ref<EntityStore> attackerEntityRef`
- `UUIDComponent attackerUuidComponent`
- `BuilderCodec<KillObjectiveTask> CODEC`  
  _final_
- `int index`
- `String key`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void checkKilledEntity(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> npcRef, @Nonnull Objective objective, @Nonnull NPCEntity npc, @Nonnull Damage info)`  
  _public_
- **method** `KillObjectiveTaskAsset getAsset()`  
  _public_
- **ctor** `getAsset()`
- **ctor** `getIndex(key)`
- **ctor** `getNpcGroupId()`
- **ctor** `getRef()`
- **method** `new IllegalArgumentException("Unknown npc group! " + key)`
- **ctor** `increaseTaskCompletion(store, npcRef, 1, objective)`
- **method** `public KillObjectiveTask(@Nonnull KillObjectiveTaskAsset asset, int taskSetIndex, int taskIndex)`
- **method** `protected KillObjectiveTask()`


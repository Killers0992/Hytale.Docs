# builtin/adventure/npcobjectives/npc/SensorHasTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/npcobjectives/npc/SensorHasTask.java`

## Types

### class `SensorHasTask`

```java
public class SensorHasTask extends SensorBase
```

#### Fields

- `EntitySupport entitySupport`
- `return false`
- `return false`
- `return false`
- `boolean match`
- `return match`
- `return null`
- `NPCObjectivesPlugin objectiveSystem`
- `Ref<EntityStore> target`
- `Archetype<EntityStore> targetArchetype`
- `UUID targetUuid`
- `UUIDComponent targetUuidComponent`
- `String[] tasksById`  
  _final_
- `UUID uuid`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `addTargetPlayerActiveTask(taskById)`
- **ctor** `for(String taskById : this.tasksById)`
- **ctor** `get()`
- **ctor** `getArchetype(target)`
- **ctor** `getEntitySupport()`
- **ctor** `getInteractionIterationTarget()`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getTasksById(support)`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public SensorHasTask(@Nonnull BuilderSensorHasTask builder, @Nonnull BuilderSupport support)`


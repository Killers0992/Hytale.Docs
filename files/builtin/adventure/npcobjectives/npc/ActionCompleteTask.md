# builtin/adventure/npcobjectives/npc/ActionCompleteTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/npcobjectives/npc/ActionCompleteTask.java`

## Types

### class `ActionCompleteTask`

```java
public class ActionCompleteTask extends ActionPlayAnimation
```

#### Fields

- `List<String> activeTasks`
- `String animation`
- `return false`
- `return false`
- `int i`
- `UUIDComponent parentUuidComponent`
- `boolean playAnimation`  
  _final_
- `Ref<EntityStore> target`
- `boolean targetExists`
- `PlayerRef targetPlayerRefComponent`
- `Ref<EntityStore> targetPlayerReference`
- `return true`

#### Methods / Constructors

- **method** `public ActionCompleteTask(@Nonnull BuilderActionCompleteTask builder, @Nonnull BuilderSupport support)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `for(int i = 0; i < activeTasks.size()`
- **ctor** `getInteractionIterationTarget()`
- **ctor** `getInteractionIterationTarget()`
- **ctor** `getTargetPlayerActiveTasks()`
- **ctor** `if(activeTasks != null)`
- **ctor** `if(this.playAnimation && animation != null)`
- **ctor** `isPlayAnimation(support)`
- **ctor** `setAnimationId(animation)`


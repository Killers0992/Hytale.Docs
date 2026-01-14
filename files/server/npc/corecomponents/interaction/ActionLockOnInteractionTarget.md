# server/npc/corecomponents/interaction/ActionLockOnInteractionTarget.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/interaction/ActionLockOnInteractionTarget.java`

## Types

### class `ActionLockOnInteractionTarget`

```java
public class ActionLockOnInteractionTarget extends ActionBase
```

#### Fields

- `Ref<EntityStore> target`
- `int targetSlot`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `public ActionLockOnInteractionTarget(@Nonnull BuilderActionLockOnInteractionTarget builderActionBase, @Nonnull BuilderSupport support)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getInteractionIterationTarget()`
- **ctor** `getTargetSlot(support)`
- **ctor** `setMarkedEntity(this.targetSlot, target)`


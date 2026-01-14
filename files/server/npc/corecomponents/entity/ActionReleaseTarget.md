# server/npc/corecomponents/entity/ActionReleaseTarget.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/ActionReleaseTarget.java`

## Types

### class `ActionReleaseTarget`

```java
public class ActionReleaseTarget extends ActionBase
```

#### Fields

- `int targetSlot`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `public ActionReleaseTarget(@Nonnull BuilderActionReleaseTarget builder, @Nonnull BuilderSupport support)`
- **ctor** `clearMarkedEntity(this.targetSlot)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getTargetSlot(support)`


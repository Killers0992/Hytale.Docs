# server/npc/corecomponents/lifecycle/ActionRemove.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/lifecycle/ActionRemove.java`

## Types

### class `ActionRemove`

```java
public class ActionRemove extends ActionBase
```

#### Fields

- `Ref<EntityStore> targetRef`
- `return true`
- `boolean useTarget`  
  _final_

#### Methods / Constructors

- **method** `public ActionRemove(@Nonnull BuilderActionRemove builder, @Nonnull BuilderSupport builderSupport)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getUseTarget(builderSupport)`
- **ctor** `removeEntity(targetRef, RemoveReason.REMOVE)`


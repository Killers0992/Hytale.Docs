# server/flock/corecomponents/ActionFlockSetTarget.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/corecomponents/ActionFlockSetTarget.java`

## Types

### class `ActionFlockSetTarget`

```java
public class ActionFlockSetTarget extends ActionBase
```

#### Fields

- `boolean clear`  
  _final_
- `return false`
- `Ref<EntityStore> target`
- `Ref<EntityStore> targetRef`
- `String targetSlot`  
  _final_
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public ActionFlockSetTarget(@Nonnull BuilderActionFlockSetTarget builderActionFlockSetTarget, @Nonnull BuilderSupport support)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `flockSetTarget(this.targetSlot, null, store)`
- **ctor** `flockSetTarget(this.targetSlot, targetRef, store)`
- **ctor** `getTarget()`
- **ctor** `getTargetSlot(support)`
- **ctor** `if(this.clear)`
- **ctor** `if(this.clear)`
- **ctor** `isClear()`
- **ctor** `return(target != null)`


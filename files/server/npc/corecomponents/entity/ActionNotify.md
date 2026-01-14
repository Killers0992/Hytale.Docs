# server/npc/corecomponents/entity/ActionNotify.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/ActionNotify.java`

## Types

### class `ActionNotify`

```java
public class ActionNotify extends ActionBase
```

#### Fields

- `BeaconSupport beaconSupport`
- `double expirationTime`  
  _final_
- `String message`  
  _final_
- `Ref<EntityStore> targetRef`
- `return true`
- `int usedTargetSlot`  
  _final_

#### Methods / Constructors

- **method** `public ActionNotify(@Nonnull BuilderActionNotify builderActionBase, @Nonnull BuilderSupport support)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getExpirationTime()`
- **ctor** `getMarkedEntityRef(this.usedTargetSlot)`
- **ctor** `getMessage(support)`
- **ctor** `getTarget()`
- **ctor** `getUsedTargetSlot(support)`
- **ctor** `if(this.usedTargetSlot >= 0)`
- **ctor** `if(targetRef != null)`
- **ctor** `postMessage(this.message, ref, this.expirationTime)`


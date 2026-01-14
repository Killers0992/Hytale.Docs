# server/npc/corecomponents/world/ActionSetLeashPosition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/ActionSetLeashPosition.java`

## Types

### class `ActionSetLeashPosition`

```java
public class ActionSetLeashPosition extends ActionBase /* */
```

#### Fields

- `Vector3f entityBodyRotation`
- `TransformComponent entityTransformComponent`
- `NPCEntity selfNpcComponent`
- `Ref<EntityStore> targetRef`
- `boolean toCurrent`  
  _final_
- `boolean toTarget`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `public ActionSetLeashPosition(@Nonnull BuilderActionSetLeashPosition builderActionSetLeashPosition)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getRotation()`
- **ctor** `if(this.toCurrent)`
- **method** `else if(this.toTarget && /* 50 */ sensorInfo != null)`
- **ctor** `if(targetRef != null)`
- **ctor** `isToCurrent()`
- **ctor** `isToTarget()`
- **method** `void setLeashPosition(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_


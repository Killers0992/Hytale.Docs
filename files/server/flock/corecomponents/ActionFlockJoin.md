# server/flock/corecomponents/ActionFlockJoin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/corecomponents/ActionFlockJoin.java`

## Types

### class `ActionFlockJoin`

```java
public class ActionFlockJoin extends ActionBase
```

#### Fields

- `return false`
- `Ref<EntityStore> flockReference`
- `boolean forceJoin`  
  _final_
- `Ref<EntityStore> target`
- `Ref<EntityStore> targetFlockReference`
- `FlockMembership targetMembership`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public ActionFlockJoin(@Nonnull BuilderActionFlockJoin builderActionFlockJoin)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `createFlock(store, role)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `if(flockReference != null)`
- **method** `else if(targetFlockReference != null)`
- **ctor** `isForceJoin()`
- **ctor** `join(target, flockReference, store)`
- **ctor** `join(ref, targetFlockReference, store)`
- **ctor** `join(ref, flockReference, store)`
- **ctor** `join(target, flockReference, store)`
- **ctor** `join(target, flockReference, store)`
- **ctor** `join(ref, flockReference, store)`


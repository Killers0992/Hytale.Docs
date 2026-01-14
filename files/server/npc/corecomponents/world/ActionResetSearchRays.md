# server/npc/corecomponents/world/ActionResetSearchRays.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/ActionResetSearchRays.java`

## Types

### class `ActionResetSearchRays`

```java
public class ActionResetSearchRays extends ActionBase
```

#### Fields

- `int[] searchRayIds`  
  _final_
- `return true`
- `return true`
- `WorldSupport worldSupport`

#### Methods / Constructors

- **method** `public ActionResetSearchRays(@Nonnull BuilderActionResetSearchRays builder, @Nonnull BuilderSupport support)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `for(int id : this.searchRayIds)`
- **ctor** `getIds(support)`
- **ctor** `getWorldSupport()`
- **ctor** `if(this.searchRayIds.length == 0)`
- **ctor** `resetAllCachedSearchRayPositions()`
- **ctor** `resetCachedSearchRayPosition(id)`


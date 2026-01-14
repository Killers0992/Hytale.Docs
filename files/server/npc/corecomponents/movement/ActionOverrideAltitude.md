# server/npc/corecomponents/movement/ActionOverrideAltitude.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/movement/ActionOverrideAltitude.java`

## Types

### class `ActionOverrideAltitude`

```java
public class ActionOverrideAltitude extends ActionBase /* */
```

#### Fields

- `double[] desiredRange`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `public ActionOverrideAltitude(@Nonnull BuilderActionOverrideAltitude builder, @Nonnull BuilderSupport support)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getDesiredAltitudeRange(support)`
- **ctor** `setDesiredAltitudeOverride(this.desiredRange)`


# server/npc/corecomponents/entity/ActionOverrideAttitude.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/ActionOverrideAttitude.java`

## Types

### class `ActionOverrideAttitude`

```java
public class ActionOverrideAttitude extends ActionBase
```

#### Fields

- `Attitude attitude`  
  _final_
- `double duration`  
  _final_
- `Ref<EntityStore> target`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public ActionOverrideAttitude(@Nonnull BuilderActionOverrideAttitude builder, @Nonnull BuilderSupport support)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getAttitude(support)`
- **ctor** `getDuration(support)`
- **ctor** `getTarget()`
- **ctor** `overrideAttitude(target, this.attitude, this.duration)`
- **ctor** `requireAttitudeOverrideMemory()`


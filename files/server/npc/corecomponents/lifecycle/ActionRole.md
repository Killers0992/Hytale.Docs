# server/npc/corecomponents/lifecycle/ActionRole.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/lifecycle/ActionRole.java`

## Types

### class `ActionRole`

```java
public class ActionRole extends ActionBase /* */
```

#### Fields

- `boolean changeAppearance`  
  _final_
- `return false`
- `String kind`  
  _final_
- `int roleIndex`  
  _final_
- `String[] split`
- `String state`  
  _final_
- `String stateString`
- `String subState`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `public ActionRole(@Nonnull BuilderActionRole builder, @Nonnull BuilderSupport builderSupport)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getChangeAppearance(builderSupport)`
- **ctor** `getIndex(this.kind)`
- **ctor** `getRole(builderSupport)`
- **ctor** `getState(builderSupport)`
- **ctor** `if(stateString != null)`
- **ctor** `setReachedTerminalAction(true)`
- **ctor** `split("\\.")`


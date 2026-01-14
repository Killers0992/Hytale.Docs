# server/npc/corecomponents/utility/ActionSetFlag.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/ActionSetFlag.java`

## Types

### class `ActionSetFlag`

```java
public class ActionSetFlag extends ActionBase
```

#### Fields

- `int flagIndex`  
  _final_
- `return true`
- `boolean value`  
  _final_

#### Methods / Constructors

- **method** `public ActionSetFlag(@Nonnull BuilderActionSetFlag builder, @Nonnull BuilderSupport support)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getFlagSlot(support)`
- **ctor** `getValue(support)`
- **ctor** `setFlag(this.flagIndex, this.value)`


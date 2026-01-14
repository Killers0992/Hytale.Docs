# server/npc/corecomponents/world/ActionResetBlockSensors.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/ActionResetBlockSensors.java`

## Types

### class `ActionResetBlockSensors`

```java
public class ActionResetBlockSensors extends ActionBase
```

#### Fields

- `int[] blockSets`  
  _final_
- `return true`
- `return true`
- `WorldSupport worldSupport`

#### Methods / Constructors

- **method** `public ActionResetBlockSensors(@Nonnull BuilderActionResetBlockSensors builder, @Nonnull BuilderSupport support)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `for(int blockSet : this.blockSets)`
- **ctor** `getBlockSets(support)`
- **ctor** `getWorldSupport()`
- **ctor** `if(this.blockSets.length == 0)`
- **ctor** `registerBlockSensorResetAction(blockSet)`
- **ctor** `resetAllBlockSensors()`
- **ctor** `resetBlockSensorFoundBlock(blockSet)`


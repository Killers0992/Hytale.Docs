# server/npc/corecomponents/entity/ActionSetStat.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/ActionSetStat.java`

## Types

### class `ActionSetStat`

```java
public class ActionSetStat extends ActionBase
```

#### Fields

- `boolean add`  
  _final_
- `EntityStatMap entityStatMapComponent`
- `return false`
- `int stat`  
  _final_
- `EntityStatMap> STAT_MAP_COMPONENT_TYPE`
- `return true`
- `float value`  
  _final_

#### Methods / Constructors

- **method** `public ActionSetStat(@Nonnull BuilderActionSetStat builder, @Nonnull BuilderSupport support)`
- **ctor** `addStatValue(this.stat, this.value)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getComponent(ref, STAT_MAP_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getStat(support)`
- **ctor** `getValue(support)`
- **ctor** `if(this.add)`
- **ctor** `isAdd(support)`
- **ctor** `setStatValue(this.stat, this.value)`


# server/npc/corecomponents/statemachine/SensorState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/statemachine/SensorState.java`

## Types

### class `SensorState`

```java
public class SensorState extends SensorBase /* */
```

#### Fields

- `int componentIndex`  
  _final_
- `boolean componentLocal`  
  _final_
- `boolean defaultSubState`  
  _final_
- `return null`
- `int state`  
  _final_
- `StateSupport stateSupport`
- `int subState`  
  _final_

#### Methods / Constructors

- **ctor** `addField("Component local state: " + this.state)`
- **ctor** `getComponentIndex()`
- **method** `void getInfo(@Nonnull Role role, @Nonnull ComponentInfo holder)`  
  _public_
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getState()`
- **ctor** `getStateSupport()`
- **ctor** `getSubStateIndex()`
- **ctor** `if(this.componentLocal)`
- **ctor** `isComponentLocal()`
- **ctor** `isDefaultSubState()`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public SensorState(@Nonnull BuilderSensorState builder, @Nonnull BuilderSupport support)`


# server/npc/corecomponents/statemachine/ActionState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/statemachine/ActionState.java`

## Types

### class `ActionState`

```java
public class ActionState extends ActionBase
```

#### Fields

- `boolean clearOnce`  
  _final_
- `int componentIndex`  
  _final_
- `boolean componentLocal`  
  _final_
- `int state`  
  _final_
- `StateEvaluator stateEvaluatorComponent`
- `int subState`  
  _final_
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public ActionState(@Nonnull BuilderActionState builderActionState, @Nonnull BuilderSupport support)`
- **ctor** `addField("Component local state: " + this.state)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getComponentIndex()`
- **method** `void getInfo(@Nonnull Role role, @Nonnull ComponentInfo holder)`  
  _public_
- **ctor** `getStateIndex()`
- **ctor** `getSubStateIndex()`
- **ctor** `if(this.componentLocal)`
- **ctor** `if(this.componentLocal)`
- **ctor** `isClearState()`
- **ctor** `isComponentLocal()`
- **ctor** `setComponentState(this.componentIndex, this.state)`
- **ctor** `setState(this.state, this.subState, this.clearOnce, false)`


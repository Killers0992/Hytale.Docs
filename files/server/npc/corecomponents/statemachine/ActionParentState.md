# server/npc/corecomponents/statemachine/ActionParentState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/statemachine/ActionParentState.java`

## Types

### class `ActionParentState`

```java
public class ActionParentState extends ActionBase
```

#### Fields

- `int state`  
  _final_
- `StateEvaluator stateEvaluatorComponent`
- `StatePair statePair`
- `int subState`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `public ActionParentState(@Nonnull BuilderActionParentState builderActionState, @Nonnull BuilderSupport support)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getState()`
- **ctor** `getStatePair(support)`
- **ctor** `getSubState()`
- **ctor** `setState(this.state, this.subState, true, false)`


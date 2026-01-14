# server/npc/corecomponents/movement/ActionCrouch.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/movement/ActionCrouch.java`

## Types

### class `ActionCrouch`

```java
public class ActionCrouch extends ActionBase /* */
```

#### Fields

- `boolean crouching`  
  _final_
- `MovementStatesComponent movementStatesComponent`
- `return true`

#### Methods / Constructors

- **method** `public ActionCrouch(@Nonnull BuilderActionBase builderActionBase, boolean crouching)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `if(movementStatesComponent != null)`
- **ctor** `super(builderActionBase)`


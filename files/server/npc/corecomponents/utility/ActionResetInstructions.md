# server/npc/corecomponents/utility/ActionResetInstructions.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/ActionResetInstructions.java`

## Types

### class `ActionResetInstructions`

```java
public class ActionResetInstructions extends ActionBase
```

#### Fields

- `int[] instructions`  
  _final_
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public ActionResetInstructions(@Nonnull BuilderActionResetInstructions builder, @Nonnull BuilderSupport support)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `for(int instruction : this.instructions)`
- **ctor** `getInstructions(support)`
- **ctor** `if(this.instructions.length == 0)`
- **ctor** `resetAllInstructions()`
- **ctor** `resetInstruction(instruction)`
- **method** `boolean resetInstructions(@Nonnull Role role, double dt)`  
  _protected_


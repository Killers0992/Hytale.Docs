# server/npc/corecomponents/interaction/ActionSetInteractable.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/interaction/ActionSetInteractable.java`

## Types

### class `ActionSetInteractable`

```java
public class ActionSetInteractable extends ActionBase /* */
```

#### Fields

- `String hint`  
  _final_
- `boolean setTo`  
  _final_
- `boolean showPrompt`  
  _final_
- `StateSupport stateSupport`
- `return true`

#### Methods / Constructors

- **method** `public ActionSetInteractable(@Nonnull BuilderActionSetInteractable builder, @Nonnull BuilderSupport support)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getHint()`
- **ctor** `getSetTo(support)`
- **ctor** `getShowPrompt()`
- **ctor** `getStateSupport()`


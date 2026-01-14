# server/npc/corecomponents/world/ActionSetBlockToPlace.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/ActionSetBlockToPlace.java`

## Types

### class `ActionSetBlockToPlace`

```java
public class ActionSetBlockToPlace extends ActionBase
```

#### Fields

- `String blockType`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `public ActionSetBlockToPlace(@Nonnull BuilderActionSetBlockToPlace builder, @Nonnull BuilderSupport support)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getBlockType(support)`
- **ctor** `setBlockToPlace(this.blockType)`


# server/npc/corecomponents/lifecycle/ActionDespawn.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/lifecycle/ActionDespawn.java`

## Types

### class `ActionDespawn`

```java
public class ActionDespawn extends ActionBase
```

#### Fields

- `boolean force`  
  _final_
- `NPCEntity npcComponent`
- `return true`

#### Methods / Constructors

- **method** `public ActionDespawn(@Nonnull BuilderActionDespawn builderActionDespawn)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `if(this.force)`
- **ctor** `isForced()`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `setToDespawn()`


# server/npc/corecomponents/lifecycle/ActionDelayDespawn.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/lifecycle/ActionDelayDespawn.java`

## Types

### class `ActionDelayDespawn`

```java
public class ActionDelayDespawn extends ActionBase
```

#### Fields

- `double delay`
- `NPCEntity npcEntity`
- `boolean shorten`  
  _final_
- `float time`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `public ActionDelayDespawn(@Nonnull BuilderActionDelayDespawn builderActionDelayDespawn)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getDespawnTime()`
- **ctor** `getShorten()`
- **ctor** `getTime()`
- **ctor** `setDespawnTime(this.time)`


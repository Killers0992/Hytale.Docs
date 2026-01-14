# server/npc/corecomponents/audiovisual/ActionPlaySound.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/audiovisual/ActionPlaySound.java`

## Types

### class `ActionPlaySound`

```java
public class ActionPlaySound extends ActionBase
```

#### Fields

- `NPCEntity npcComponent`
- `Vector3d position`
- `int soundEventIndex`  
  _final_
- `TransformComponent transformComponent`
- `return true`

#### Methods / Constructors

- **method** `public ActionPlaySound(@Nonnull BuilderActionPlaySound builderActionPlaySound, @Nonnull BuilderSupport support)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getPosition()`
- **ctor** `getSoundEventIndex(support)`


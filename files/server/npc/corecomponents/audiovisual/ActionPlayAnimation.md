# server/npc/corecomponents/audiovisual/ActionPlayAnimation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/audiovisual/ActionPlayAnimation.java`

## Types

### class `ActionPlayAnimation`

```java
public class ActionPlayAnimation extends ActionBase
```

#### Fields

- `String animationId`  
  _protected_
- `NPCEntity npcComponent`
- `NPCAnimationSlot slot`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `public ActionPlayAnimation(@Nonnull BuilderActionPlayAnimation builderActionPlayAnimation, @Nonnull BuilderSupport support)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getAnimationId(support)`
- **ctor** `getSlot()`
- **method** `void setAnimationId(String animationId)`  
  _protected_


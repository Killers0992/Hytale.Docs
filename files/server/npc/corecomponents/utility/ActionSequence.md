# server/npc/corecomponents/utility/ActionSequence.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/ActionSequence.java`

## Types

### class `ActionSequence`

```java
public class ActionSequence extends ActionBase implements IAnnotatedComponentCollection
```

#### Fields

- `ActionList actions`  
  _final_

#### Methods / Constructors

- **ctor** `actionCount()`
- **method** `public ActionSequence(@Nonnull BuilderActionSequence builder, @Nonnull BuilderSupport support)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void clearOnce()`  
  _public_
- **ctor** `clearOnce()`
- **ctor** `clearOnce()`
- **method** `int componentCount()`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getActionList(support)`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **ctor** `getComponent(index)`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **method** `void setContext(IAnnotatedComponent parent, int index)`  
  _public_
- **ctor** `setContext(parent, index)`
- **ctor** `setContext(parent)`
- **method** `void setOnce()`  
  _public_
- **ctor** `setOnce()`
- **ctor** `setOnce()`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`


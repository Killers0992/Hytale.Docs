# server/npc/corecomponents/WeightedAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/WeightedAction.java`

## Types

### class `WeightedAction`

```java
public class WeightedAction extends AnnotatedComponentBase implements Action
```

#### Fields

- `Action action`  
  _final_
- `double weight`  
  _final_

#### Methods / Constructors

- **method** `void activate(Role role, InfoProvider infoProvider)`  
  _public_
- **ctor** `activate(role, infoProvider)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `canExecute(ref, role, sensorInfo, dt, store)`
- **method** `void clearOnce()`  
  _public_
- **ctor** `clearOnce()`
- **method** `void deactivate(Role role, InfoProvider infoProvider)`  
  _public_
- **ctor** `deactivate(role, infoProvider)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getAction(support)`
- **method** `void getInfo(Role role, ComponentInfo holder)`  
  _public_
- **ctor** `getInfo(role, holder)`
- **ctor** `getWeight(support)`
- **method** `double getWeight()`  
  _public_
- **method** `boolean isActivated()`  
  _public_
- **ctor** `isActivated()`
- **method** `boolean isTriggered()`  
  _public_
- **ctor** `isTriggered()`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **method** `boolean processDelay(float dt)`  
  _public_
- **ctor** `processDelay(dt)`
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **method** `void setOnce()`  
  _public_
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
- **method** `public WeightedAction(@Nonnull BuilderWeightedAction builder, @Nonnull BuilderSupport support)`


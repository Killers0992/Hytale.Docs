# server/npc/corecomponents/utility/SensorNot.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/SensorNot.java`

## Types

### class `SensorNot`

```java
public class SensorNot extends SensorBase implements IAnnotatedComponentCollection
```

#### Fields

- `int autoUnlockTargetSlot`  
  _final_
- `DebugSupport debugSupport`
- `return false`
- `EntityPositionProvider positionProvider`  
  _final_
- `Sensor sensor`  
  _final_
- `Ref<EntityStore> targetRef`
- `int targetSlot`  
  _final_
- `return true`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clearMarkedEntity(this.autoUnlockTargetSlot)`
- **method** `int componentCount()`  
  _public_
- **method** `void done()`  
  _public_
- **ctor** `done()`
- **method** `new EntityPositionProvider()`
- **ctor** `getAutoUnlockTargetSlot(support)`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **ctor** `getDebugSupport()`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getUsedTargetSlot(support)`
- **method** `new IndexOutOfBoundsException()`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **method** `public SensorNot(@Nonnull BuilderSensorNot builder, @Nonnull BuilderSupport support, Sensor sensor)`
- **method** `void setContext(IAnnotatedComponent parent, int index)`  
  _public_
- **ctor** `setContext(parent, index)`
- **ctor** `setLastFailingSensor(this.sensor)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`


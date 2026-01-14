# server/npc/corecomponents/utility/SensorAdjustPosition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/SensorAdjustPosition.java`

## Types

### class `SensorAdjustPosition`

```java
public class SensorAdjustPosition extends SensorBase /* */ implements IAnnotatedComponentCollection
```

#### Fields

- `DebugSupport debugSupport`
- `return false`
- `return false`
- `Vector3d offset`  
  _final_
- `IPositionProvider otherPositionProvider`
- `PositionProvider positionProvider`  
  _final_
- `Sensor sensor`  
  _final_
- `InfoProvider sensorInfo`
- `return true`
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **ctor** `clear()`
- **method** `int componentCount()`  
  _public_
- **method** `void done()`  
  _public_
- **ctor** `done()`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **ctor** `getDebugSupport()`
- **ctor** `getOffset(support)`
- **ctor** `getPositionProvider()`
- **ctor** `getSensorInfo()`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **method** `new IndexOutOfBoundsException()`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **method** `new PositionProvider()`
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **method** `public SensorAdjustPosition(@Nonnull BuilderSensorAdjustPosition builder, @Nonnull BuilderSupport support, Sensor sensor)`
- **method** `void setContext(IAnnotatedComponent parent, int index)`  
  _public_
- **ctor** `setContext(parent, index)`
- **ctor** `setLastFailingSensor(this.sensor)`
- **ctor** `setTarget(x, y, z)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`


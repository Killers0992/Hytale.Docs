# server/npc/corecomponents/world/SensorBlockType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/SensorBlockType.java`

## Types

### class `SensorBlockType`

```java
public class SensorBlockType extends SensorBase implements IAnnotatedComponentCollection
```

#### Fields

- `int blockId`
- `int blockSet`  
  _final_
- `WorldChunk chunk`
- `return false`
- `return false`
- `return false`
- `return false`
- `IPositionProvider positionProvider`
- `Sensor sensor`  
  _final_
- `InfoProvider sensorInfo`
- `return true`
- `World world`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **method** `int componentCount()`  
  _public_
- **method** `void done()`  
  _public_
- **ctor** `done()`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlockSet(support)`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **ctor** `getPositionProvider()`
- **ctor** `getSensorInfo()`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getSensorInfo()`
- **ctor** `getWorld()`
- **ctor** `if(chunk == null)`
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
- **method** `public SensorBlockType(@Nonnull BuilderSensorBlockType builder, @Nonnull BuilderSupport support, Sensor sensor)`
- **method** `void setContext(IAnnotatedComponent parent, int index)`  
  _public_
- **ctor** `setContext(parent, index)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`


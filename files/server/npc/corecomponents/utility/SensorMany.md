# server/npc/corecomponents/utility/SensorMany.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/SensorMany.java`

## Types

### class `SensorMany`

```java
abstract class SensorMany extends SensorBase implements IAnnotatedComponentCollection
```

#### Fields

- `int autoUnlockTargetSlot`  
  _final_
- `int i`
- `WrappedInfoProvider infoProvider`  
  _final_
- `Sensor[] sensors`  
  _final_

#### Methods / Constructors

- **method** `int componentCount()`  
  _public_
- **ctor** `createInfoProvider()`
- **method** `WrappedInfoProvider createInfoProvider()`  
  _abstract_
- **method** `void done()`  
  _public_
- **ctor** `done()`
- **ctor** `for(Sensor sensor : this.sensors)`
- **ctor** `for(Sensor sensor : this.sensors)`
- **ctor** `for(Sensor sensor : this.sensors)`
- **ctor** `for(Sensor sensor : this.sensors)`
- **ctor** `for(Sensor sensor : this.sensors)`
- **ctor** `for(Sensor sensor : this.sensors)`
- **ctor** `for(Sensor sensor : this.sensors)`
- **ctor** `for(Sensor sensor : this.sensors)`
- **ctor** `getAutoUnlockedTargetSlot(support)`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **method** `new IllegalArgumentException("Sensor list can't be null")`
- **method** `new IllegalArgumentException("Sensor in sensor list can't be null")`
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
- **method** `public SensorMany(@Nonnull BuilderSensorMany builder, @Nonnull BuilderSupport support, @Nonnull List<Sensor> sensors)`
- **method** `void setContext(IAnnotatedComponent parent, int index)`  
  _public_
- **ctor** `setContext(parent, index)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **ctor** `toArray(x$0 -> new Sensor[x$0])`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`


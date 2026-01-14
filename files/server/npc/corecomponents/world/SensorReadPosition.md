# server/npc/corecomponents/world/SensorReadPosition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/SensorReadPosition.java`

## Types

### class `SensorReadPosition`

```java
public class SensorReadPosition extends SensorBase /* */
```

#### Fields

- `double dist2`
- `Ref<EntityStore> entityRef`
- `TransformComponent entityTransformComponent`
- `return false`
- `return false`
- `return false`
- `return false`
- `double minRange`  
  _final_
- `Vector3d position`
- `PositionProvider positionProvider`  
  _final_
- `double range`  
  _final_
- `int slot`  
  _final_
- `TransformComponent transformComponent`
- `return true`
- `boolean useMarkedTarget`  
  _final_

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `distanceSquaredTo(position)`
- **ctor** `getMarkedEntityRef(this.slot)`
- **ctor** `getMinRange(support)`
- **ctor** `getPosition()`
- **ctor** `getRange(support)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getSlot(support)`
- **ctor** `getStoredPosition(this.slot)`
- **ctor** `if(this.useMarkedTarget)`
- **ctor** `if(entityRef == null)`
- **ctor** `if(dist2 > this.range * this.range || dist2 < this.minRange * this.minRange)`
- **ctor** `isUseMarkedTarget(support)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `new PositionProvider()`
- **method** `public SensorReadPosition(@Nonnull BuilderSensorReadPosition builder, @Nonnull BuilderSupport support)`
- **ctor** `setTarget(position)`


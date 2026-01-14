# server/npc/movement/GroupSteeringAccumulator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/GroupSteeringAccumulator.java`

## Types

### class `GroupSteeringAccumulator`

```java
public class GroupSteeringAccumulator
```

#### Fields

- `float collisionViewHalfAngleCosine`  
  _private_
- `Vector3d componentSelector`  
  _private_
- `int count`  
  _private_
- `double d`
- `double dx`
- `double dx`
- `double dy`
- `double dy`
- `double dz`
- `double dz`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `double maxDistance`  
  _private_
- `double maxRangeSquared`  
  _private_
- `Vector3d position`
- `Vector3d position`
- `Vector3d position`
- `double scale`
- `Vector3d sumOfDistances`  
  _final_
- `Vector3d sumOfPositions`  
  _final_
- `Vector3d sumOfVelocities`  
  _final_
- `Vector3d temp`  
  _final_
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `Vector3d velocity`
- `Vector3d velocity`
- `Velocity velocityComponent`
- `Velocity velocityComponent`
- `double w`
- `double x`  
  _private_
- `double xPosition`
- `double xViewDirection`  
  _private_
- `double y`  
  _private_
- `double yPosition`
- `double yViewDirection`  
  _private_
- `double z`  
  _private_
- `double zPosition`
- `double zViewDirection`  
  _private_

#### Methods / Constructors

- **ctor** `add(dx, dy, dz)`
- **ctor** `add(xPosition, yPosition, zPosition)`
- **ctor** `add(velocity)`
- **ctor** `add(dx * w, dy * w, dz * w)`
- **ctor** `addScaled(position, w)`
- **ctor** `addScaled(velocity, w)`
- **ctor** `assign(0.0D)`
- **ctor** `assign(0.0D)`
- **ctor** `assign(0.0D)`
- **method** `void begin(double x, double y, double z, double xViewDirection, double yViewDirection, double zViewDirection)`  
  _public_
- **method** `void begin(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `dotProduct(dx, dy, dz, this.componentSelector)`
- **method** `void end()`  
  _public_
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `int getCount()`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **method** `Vector3d getSumOfDistances()`  
  _public_
- **method** `Vector3d getSumOfPositions()`  
  _public_
- **method** `Vector3d getSumOfVelocities()`  
  _public_
- **ctor** `getVelocity()`
- **ctor** `getVelocity()`
- **ctor** `getViewDirection(headRotation, this.temp)`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **ctor** `if(this.count > 0)`
- **ctor** `normalize()`
- **ctor** `pow(d, distanceWeight)`
- **ctor** `pow(d, positionWeight)`
- **ctor** `pow(d, velocityWeight)`
- **method** `void processEntity(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void processEntity(@Nonnull Ref<EntityStore> ref, double distanceWeight, double positionWeight, double velocityWeight, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `scale(this.componentSelector)`
- **ctor** `scale(this.componentSelector)`
- **ctor** `scale(this.componentSelector)`
- **method** `void setComponentSelector(Vector3d componentSelector)`  
  _public_
- **method** `void setMaxRange(double maxRange)`  
  _public_
- **method** `void setViewConeHalfAngleCosine(float collisionViewHalfAngleCosine)`  
  _public_
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`


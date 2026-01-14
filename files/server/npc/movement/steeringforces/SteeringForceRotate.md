# server/npc/movement/steeringforces/SteeringForceRotate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/steeringforces/SteeringForceRotate.java`

## Types

### class `SteeringForceRotate`

```java
public class SteeringForceRotate implements SteeringForce /* */
```

#### Fields

- `float desiredHeading`  
  _private_
- `return false`
- `float heading`  
  _private_
- `double tolerance`  
  _private_
- `TransformComponent transformComponent`
- `return true`
- `float turnAngle`

#### Methods / Constructors

- **ctor** `clear()`
- **method** `boolean compute(@Nonnull Steering output)`  
  _public_
- **method** `double getDesiredHeading()`  
  _public_
- **method** `double getHeading()`  
  _public_
- **method** `double getTolerance()`  
  _public_
- **ctor** `getYaw()`
- **method** `void setDesiredHeading(float desiredHeading)`  
  _public_
- **method** `void setHeading(float heading)`  
  _public_
- **method** `void setHeading(Ref<EntityStore> ref, @Nonnull Entity entity, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void setTolerance(double tolerance)`  
  _public_
- **ctor** `setYaw(this.desiredHeading)`
- **ctor** `turnAngle(this.desiredHeading, this.heading)`


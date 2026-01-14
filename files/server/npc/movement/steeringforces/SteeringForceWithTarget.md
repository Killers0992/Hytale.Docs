# server/npc/movement/steeringforces/SteeringForceWithTarget.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/steeringforces/SteeringForceWithTarget.java`

## Types

### class `SteeringForceWithTarget`

```java
abstract class SteeringForceWithTarget implements SteeringForce /* */
```

#### Fields

- `Vector3d componentSelector`  
  _private_
- `Vector3d selfPosition`  
  _final_
- `Vector3d targetPosition`  
  _final_
- `return true`

#### Methods / Constructors

- **ctor** `assign(selfPosition)`
- **ctor** `assign(targetPosition)`
- **ctor** `assign(x, y, z)`
- **ctor** `assign(x, y, z)`
- **method** `boolean compute(Steering output)`  
  _public_
- **method** `Vector3d getSelfPosition()`  
  _public_
- **method** `Vector3d getTargetPosition()`  
  _public_
- **ctor** `scale(this.componentSelector)`
- **ctor** `scale(this.componentSelector)`
- **method** `void setComponentSelector(Vector3d componentSelector)`  
  _public_
- **method** `void setPositions(@Nonnull Vector3d self, @Nonnull Vector3d target)`  
  _public_
- **method** `void setSelfPosition(@Nonnull Vector3d selfPosition)`  
  _public_
- **ctor** `setSelfPosition(self)`
- **method** `void setSelfPosition(double x, double y, double z)`  
  _public_
- **method** `void setTargetPosition(@Nonnull Vector3d targetPosition)`  
  _public_
- **method** `void setTargetPosition(double x, double y, double z)`  
  _public_
- **ctor** `setTargetPosition(target)`
- **method** `new Vector3d()`
- **method** `new Vector3d()`


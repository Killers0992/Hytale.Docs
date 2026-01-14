# server/npc/movement/steeringforces/SteeringForcePursue.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/steeringforces/SteeringForcePursue.java`

## Types

### class `SteeringForcePursue`

```java
public class SteeringForcePursue extends SteeringForceWithTarget /* */
```

#### Fields

- `double distance`
- `double distanceDelta`  
  _private_
- `double distanceSquared`
- `double falloff`  
  _private_
- `return false`
- `return false`
- `double invFalloff`  
  _private_
- `double scale`
- `double slowdownDistance`  
  _private_
- `double squaredSlowdownDistance`  
  _private_
- `double squaredStopDistance`  
  _private_
- `double stopDistance`  
  _private_
- `Vector3d translation`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clearRotation()`
- **ctor** `clearRotation()`
- **method** `boolean compute(@Nonnull Steering output)`  
  _public_
- **method** `double getFalloff()`  
  _public_
- **method** `double getSlowdownDistance()`  
  _public_
- **method** `double getStopDistance()`  
  _public_
- **ctor** `getTranslation()`
- **ctor** `if(distanceSquared <= this.squaredStopDistance)`
- **ctor** `if(distanceSquared >= this.squaredSlowdownDistance)`
- **ctor** `scale(1.0D / distance)`
- **ctor** `setDistances(stopDistance, slowdownDistance)`
- **method** `void setDistances(double slowdown, double stop)`  
  _public_
- **method** `void setFalloff(double falloff)`  
  _public_
- **ctor** `setLength(scale)`
- **method** `void setSlowdownDistance(double slowdownDistance)`  
  _public_
- **method** `void setStopDistance(double stopDistance)`  
  _public_
- **ctor** `setTranslation(this.targetPosition)`
- **ctor** `sqrt(distanceSquared)`
- **ctor** `squaredLength()`
- **method** `public SteeringForcePursue()`
- **method** `public SteeringForcePursue(double stopDistance, double slowdownDistance)`
- **ctor** `subtract(this.selfPosition)`
- **ctor** `this(20.0D, 25.0D)`


# server/npc/movement/steeringforces/SteeringForceEvade.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/steeringforces/SteeringForceEvade.java`

## Types

### class `SteeringForceEvade`

```java
public class SteeringForceEvade extends SteeringForceWithTarget /* */
```

#### Fields

- `boolean adhereToDirectionHint`  
  _private_
- `float directionHint`  
  _private_
- `double distanceDelta`  
  _private_
- `double distanceSquared`
- `double falloff`  
  _private_
- `return false`
- `return false`
- `double scale`
- `double slowdownDistance`  
  _private_
- `double squaredSlowdownDistance`  
  _private_
- `double squaredStopDistance`  
  _private_
- `double stopDistance`  
  _private_
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clearRotation()`
- **method** `boolean compute(@Nonnull Steering output)`  
  _public_
- **method** `double getFalloff()`  
  _public_
- **method** `double getSlowdownDistance()`  
  _public_
- **method** `double getStopDistance()`  
  _public_
- **ctor** `if(distanceSquared >= this.squaredStopDistance)`
- **ctor** `if(distanceSquared < 1.0E-6D)`
- **ctor** `if(this.adhereToDirectionHint)`
- **ctor** `if(distanceSquared < this.squaredSlowdownDistance || this.distanceDelta == 0.0D)`
- **ctor** `normalize()`
- **method** `void setAdhereToDirectionHint(boolean adhereToDirectionHint)`  
  _public_
- **method** `void setDirectionHint(float heading)`  
  _public_
- **ctor** `setDistances(slowdownDistance, stopDistance)`
- **method** `void setDistances(double min, double max)`  
  _public_
- **method** `void setFalloff(double falloff)`  
  _public_
- **ctor** `setLength(scale)`
- **method** `void setSlowdownDistance(double slowdownDistance)`  
  _public_
- **method** `void setStopDistance(double stopDistance)`  
  _public_
- **ctor** `squaredLength()`
- **method** `public SteeringForceEvade()`
- **method** `public SteeringForceEvade(double slowdownDistance, double stopDistance)`
- **ctor** `subtract(this.targetPosition)`
- **ctor** `this(20.0D, 25.0D)`


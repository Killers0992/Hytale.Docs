# server/npc/movement/steeringforces/SteeringForceWander.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/steeringforces/SteeringForceWander.java`

## Types

### class `SteeringForceWander`

```java
public class SteeringForceWander implements SteeringForce /* */
```

#### Fields

- `double jitter`  
  _private_
- `double time`  
  _private_
- `return true`
- `double turnInterval`  
  _private_
- `Vector3d velocity`  
  _final_

#### Methods / Constructors

- **ctor** `clearRotation()`
- **method** `boolean compute(@Nonnull Steering output)`  
  _public_
- **ctor** `headingX(heading)`
- **ctor** `headingZ(heading)`
- **ctor** `if(this.time < this.turnInterval)`
- **ctor** `normalize()`
- **method** `void setHeading(float heading)`  
  _public_
- **ctor** `setTurnTime(5.0D)`
- **method** `void setTurnTime(double t)`  
  _public_
- **method** `public SteeringForceWander()`
- **method** `void updateTime(double dt)`  
  _public_
- **method** `new Vector3d(0.0D, 0.0D, -1.0D)`


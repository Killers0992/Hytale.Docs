# server/core/modules/physics/util/ForceProviderStandardState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/util/ForceProviderStandardState.java`

## Types

### class `ForceProviderStandardState`

```java
public class ForceProviderStandardState
```

#### Fields

- `double displacedMass`  
  _public_
- `double dragCoefficient`  
  _public_
- `Vector3d externalAcceleration`  
  _final_
- `Vector3d externalForce`  
  _final_
- `Vector3d externalImpulse`  
  _final_
- `Vector3d externalVelocity`  
  _final_
- `double gravity`  
  _public_
- `Vector3d nextTickVelocity`  
  _final_

#### Methods / Constructors

- **ctor** `add(this.externalVelocity)`
- **ctor** `addScaled(this.externalAcceleration, 1.0D / mass)`
- **ctor** `addScaled(this.externalImpulse, 1.0D / dt)`
- **ctor** `assign(Double.MAX_VALUE, Double.MAX_VALUE, Double.MAX_VALUE)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(this.nextTickVelocity)`
- **ctor** `assign(Double.MAX_VALUE, Double.MAX_VALUE, Double.MAX_VALUE)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **method** `void clear()`  
  _public_
- **method** `void convertToForces(double dt, double mass)`  
  _public_
- **method** `public ForceProviderStandardState()`
- **ctor** `if(this.nextTickVelocity.x < Double.MAX_VALUE)`
- **method** `void updateVelocity(@Nonnull Vector3d velocity)`  
  _public_
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`


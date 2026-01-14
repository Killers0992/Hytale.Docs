# server/core/modules/physics/util/ForceProviderStandard.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/util/ForceProviderStandard.java`

## Types

### class `ForceProviderStandard`

```java
abstract class ForceProviderStandard implements ForceProvider /* */
```

#### Fields

- `Vector3d dragForce`  
  _protected_
- `double dragForceDivSpeed`
- `Vector3d extForce`
- `double extForceY`
- `double frictionForce`
- `double gravityForce`
- `HytaleLogger LOGGER`  
  _static_
- `double speed`
- `ForceProviderStandardState standardState`

#### Methods / Constructors

- **ctor** `add(extForce)`
- **ctor** `add(this.dragForce)`
- **ctor** `clipForce(this.dragForce, accumulator.resistanceForceLimit)`
- **method** `void clipForce(@Nonnull Vector3d value, @Nonnull Vector3d threshold)`  
  _public_
- **ctor** `forEnclosingClass()`
- **method** `double getDensity()`  
  _abstract_
- **method** `ForceProviderStandardState getForceProviderStandardState()`  
  _abstract_
- **ctor** `getForceProviderStandardState()`
- **method** `double getFrictionCoefficient()`  
  _abstract_
- **ctor** `getFrictionCoefficient()`
- **method** `double getMass(double paramDouble)`  
  _abstract_
- **method** `double getProjectedArea(PhysicsBodyState paramPhysicsBodyState, double paramDouble)`  
  _abstract_
- **method** `double getVolume()`  
  _abstract_
- **ctor** `if(onGround)`
- **ctor** `if(speed > 0.0D && frictionForce > 0.0D)`
- **method** `else if(value.x > threshold.x)`
- **method** `else if(value.y > threshold.y)`
- **method** `else if(value.z > threshold.z)`
- **ctor** `scale(-dragForceDivSpeed)`
- **method** `void update(@Nonnull PhysicsBodyState bodyState, @Nonnull ForceAccumulator accumulator, boolean onGround)`  
  _public_
- **method** `new Vector3d()`


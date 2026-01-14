# server/core/modules/physics/util/PhysicsBodyStateUpdater.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/util/PhysicsBodyStateUpdater.java`

## Types

### class `PhysicsBodyStateUpdater`

```java
public class PhysicsBodyStateUpdater
```

#### Fields

- `Vector3d acceleration`  
  _protected_
- `ForceAccumulator accumulator`  
  _final_
- `double MIN_VELOCITY`  
  _static_

#### Methods / Constructors

- **ctor** `add(this.acceleration)`
- **method** `void addAcceleration(@Nonnull PhysicsBodyState state, double scale)`  
  _protected_
- **method** `void addAcceleration(@Nonnull PhysicsBodyState state)`  
  _protected_
- **ctor** `addScaled(before.velocity, dt)`
- **ctor** `addScaled(after.velocity, dt)`
- **ctor** `addScaled(this.acceleration, dt)`
- **ctor** `addScaled(this.acceleration, scale)`
- **ctor** `assign(this.acceleration)`
- **method** `void assignAcceleration(@Nonnull PhysicsBodyState state)`  
  _protected_
- **ctor** `clipToZero(MIN_VELOCITY)`
- **ctor** `clipToZero(MIN_VELOCITY)`
- **ctor** `computeAcceleration(before, onGround, forceProvider, mass, dt)`
- **method** `void computeAcceleration(double mass)`  
  _protected_
- **method** `void computeAcceleration(@Nonnull PhysicsBodyState state, boolean onGround, @Nonnull ForceProvider[] forceProviders, double mass, double timeStep)`  
  _protected_
- **ctor** `computeAcceleration(mass)`
- **ctor** `computeResultingForce(state, onGround, forceProviders, mass, timeStep)`
- **method** `void convertAccelerationToVelocity(@Nonnull PhysicsBodyState before, @Nonnull PhysicsBodyState after, double scale)`  
  _protected_
- **method** `new ForceAccumulator()`
- **ctor** `scale(1.0D / mass)`
- **method** `void update(@Nonnull PhysicsBodyState before, @Nonnull PhysicsBodyState after, double mass, double dt, boolean onGround, @Nonnull ForceProvider[] forceProvider)`  
  _public_
- **ctor** `updateAndClampVelocity(before, after, dt)`
- **method** `void updateAndClampVelocity(@Nonnull PhysicsBodyState before, @Nonnull PhysicsBodyState after, double dt)`  
  _protected_
- **method** `void updatePositionAfterVelocity(@Nonnull PhysicsBodyState before, @Nonnull PhysicsBodyState after, double dt)`  
  _static_
- **ctor** `updatePositionBeforeVelocity(before, after, dt)`
- **method** `void updatePositionBeforeVelocity(@Nonnull PhysicsBodyState before, @Nonnull PhysicsBodyState after, double dt)`  
  _static_
- **ctor** `updateVelocity(before, after, dt)`
- **method** `void updateVelocity(@Nonnull PhysicsBodyState before, @Nonnull PhysicsBodyState after, double dt)`  
  _protected_
- **method** `new Vector3d()`


# server/core/modules/physics/util/PhysicsBodyStateUpdaterRK4.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/util/PhysicsBodyStateUpdaterRK4.java`

## Types

### class `PhysicsBodyStateUpdaterRK4`

```java
public class PhysicsBodyStateUpdaterRK4 extends PhysicsBodyStateUpdater /* */
```

#### Fields

- `double halfTime`
- `PhysicsBodyState state`  
  _final_

#### Methods / Constructors

- **ctor** `addAcceleration(after, 2.0D)`
- **ctor** `addAcceleration(after, 2.0D)`
- **ctor** `addAcceleration(after)`
- **ctor** `assignAcceleration(after)`
- **ctor** `computeAcceleration(before, onGround, forceProvider, mass, halfTime)`
- **ctor** `computeAcceleration(this.state, onGround, forceProvider, mass, halfTime)`
- **ctor** `computeAcceleration(this.state, onGround, forceProvider, mass, halfTime)`
- **ctor** `computeAcceleration(this.state, onGround, forceProvider, mass, dt)`
- **ctor** `convertAccelerationToVelocity(before, after, dt / 6.0D)`
- **method** `new PhysicsBodyState()`
- **method** `void update(@Nonnull PhysicsBodyState before, @Nonnull PhysicsBodyState after, double mass, double dt, boolean onGround, @Nonnull ForceProvider[] forceProvider)`  
  _public_
- **ctor** `updatePositionAfterVelocity(before, this.state, halfTime)`
- **ctor** `updatePositionAfterVelocity(before, this.state, dt)`
- **ctor** `updatePositionAfterVelocity(before, after, dt)`
- **ctor** `updatePositionBeforeVelocity(before, this.state, halfTime)`
- **ctor** `updateVelocity(before, this.state, halfTime)`
- **ctor** `updateVelocity(before, this.state, halfTime)`
- **ctor** `updateVelocity(before, this.state, dt)`


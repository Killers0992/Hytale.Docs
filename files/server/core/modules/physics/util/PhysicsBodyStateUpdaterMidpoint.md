# server/core/modules/physics/util/PhysicsBodyStateUpdaterMidpoint.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/util/PhysicsBodyStateUpdaterMidpoint.java`

## Types

### class `PhysicsBodyStateUpdaterMidpoint`

```java
public class PhysicsBodyStateUpdaterMidpoint extends PhysicsBodyStateUpdater /* */
```

#### Fields

- `double halfTime`

#### Methods / Constructors

- **ctor** `computeAcceleration(before, onGround, forceProvider, mass, halfTime)`
- **ctor** `computeAcceleration(after, onGround, forceProvider, mass, dt)`
- **method** `void update(@Nonnull PhysicsBodyState before, @Nonnull PhysicsBodyState after, double mass, double dt, boolean onGround, @Nonnull ForceProvider[] forceProvider)`  
  _public_
- **ctor** `updateAndClampVelocity(before, after, dt)`
- **ctor** `updatePositionAfterVelocity(before, after, dt)`
- **ctor** `updatePositionBeforeVelocity(before, after, halfTime)`
- **ctor** `updateVelocity(before, after, halfTime)`


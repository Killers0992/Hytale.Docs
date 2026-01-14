# server/core/modules/physics/util/ForceAccumulator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/util/ForceAccumulator.java`

## Types

### class `ForceAccumulator`

```java
public class ForceAccumulator
```

#### Fields

- `Vector3d force`  
  _final_
- `Vector3d resistanceForceLimit`  
  _final_
- `double speed`  
  _public_

#### Methods / Constructors

- **ctor** `assign(Vector3d.ZERO)`
- **method** `void computeResultingForce(@Nonnull PhysicsBodyState state, boolean onGround, @Nonnull ForceProvider[] forceProviders, double mass, double timeStep)`  
  _protected_
- **method** `void initialize(@Nonnull PhysicsBodyState state, double mass, double timeStep)`  
  _public_
- **ctor** `initialize(state, mass, timeStep)`
- **ctor** `length()`
- **ctor** `scale(-mass / timeStep)`
- **ctor** `update(state, this, onGround)`
- **method** `new Vector3d()`
- **method** `new Vector3d()`


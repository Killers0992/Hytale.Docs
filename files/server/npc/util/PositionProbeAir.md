# server/npc/util/PositionProbeAir.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/PositionProbeAir.java`

## Types

### class `PositionProbeAir`

```java
public class PositionProbeAir extends PositionProbeBase /* */
```

#### Fields

- `boolean collideWithFluid`  
  _protected_
- `return false`
- `boolean inAir`  
  _protected_
- `boolean isOnGround`
- `boolean onSolid`  
  _protected_
- `return true`

#### Methods / Constructors

- **method** `boolean blockTest(int code, @Nonnull BoxBlockIntersectionEvaluator boxBlockIntersection, @Nonnull CollisionConfig config)`  
  _private_
- **ctor** `if(config.blockMaterial == BlockMaterial.Solid)`
- **ctor** `if(isOnGround && config.blockY > this.groundLevel)`
- **method** `boolean isInAir()`  
  _public_
- **ctor** `isOnGround()`
- **method** `boolean isOnSolid()`  
  _public_
- **method** `boolean probePosition(@Nonnull Ref<EntityStore> ref, @Nonnull Box boundingBox, @Nonnull Vector3d position, @Nonnull CollisionResult collisionResult, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `probePosition(ref, boundingBox, position, collisionResult, this, PositionProbeAir::blockTest, 6, componentAccessor)`
- **method** `void reset()`  
  _protected_
- **ctor** `reset()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `touchesCeil()`


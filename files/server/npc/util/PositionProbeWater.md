# server/npc/util/PositionProbeWater.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/PositionProbeWater.java`

## Types

### class `PositionProbeWater`

```java
public class PositionProbeWater extends PositionProbeBase /* */
```

#### Fields

- `return false`
- `boolean fluid`
- `boolean isOnGround`
- `boolean solid`
- `return solid`
- `boolean submerged`
- `double ySwim`  
  _private_
- `double yTop`

#### Methods / Constructors

- **method** `boolean blockTest(int code, @Nonnull BoxBlockIntersectionEvaluator boxBlockIntersection, @Nonnull CollisionConfig config)`  
  _private_
- **ctor** `if(isOnGround && config.blockY > this.groundLevel)`
- **ctor** `isOnGround()`
- **method** `boolean probePosition(@Nonnull Ref<EntityStore> ref, @Nonnull Box boundingBox, @Nonnull Vector3d position, @Nonnull CollisionResult collisionResult, double swimDepth, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return probePosition(ref, boundingBox, position, collisionResult, this, PositionProbeWater::blockTest, 6, componentAccessor)`
- **method** `void reset()`  
  _protected_
- **ctor** `reset()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `touchesCeil()`


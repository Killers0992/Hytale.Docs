# server/npc/corecomponents/world/SensorSearchRay.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/SensorSearchRay.java`

## Types

### class `SensorSearchRay`

```java
public class SensorSearchRay extends SensorBase
```

#### Fields

- `float angle`  
  _final_
- `RayBlockHitTest blockRaySearch`
- `int blockSet`  
  _final_
- `Vector3d cachedPosition`
- `WorldChunk chunk`
- `return false`
- `return false`
- `return false`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `int id`  
  _final_
- `short lastBlockRevision`  
  _protected_
- `Vector3d lastCheckedPosition`  
  _final_
- `float lastCheckedYaw`  
  _protected_
- `float minRetestAngle`  
  _final_
- `double minRetestMove`
- `double minRetestMoveSquared`  
  _final_
- `Vector3d position`
- `PositionProvider positionProvider`  
  _final_
- `double range`  
  _final_
- `boolean result`
- `return result`
- `BlockSection section`
- `Vector3d targetPosition`
- `double throttleTime`  
  _final_
- `double throttleTimeRemaining`  
  _protected_
- `TransformComponent transformComponent`
- `return true`
- `World world`

#### Methods / Constructors

- **ctor** `assign(Vector3d.MIN)`
- **ctor** `assign(Vector3d.MIN)`
- **ctor** `assign(position)`
- **ctor** `assign(targetPosition.x + 0.5D, targetPosition.y + 0.5D, targetPosition.z + 0.5D)`
- **ctor** `assign(Vector3d.MIN)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `get()`
- **ctor** `getAngle(support)`
- **ctor** `getBlockSet(support)`
- **ctor** `getCachedSearchRayPosition(this.id)`
- **ctor** `getHitPosition()`
- **ctor** `getId(support)`
- **ctor** `getLastBlockRevision()`
- **ctor** `getMinRetestAngle(support)`
- **ctor** `getMinRetestMove(support)`
- **ctor** `getPosition()`
- **ctor** `getRange(support)`
- **ctor** `getRotation()`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getThrottleTime(support)`
- **ctor** `getWorld()`
- **ctor** `getYaw()`
- **ctor** `if(chunk != null)`
- **ctor** `if(result)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `new PositionProvider()`
- **ctor** `run(this.range)`
- **method** `public SensorSearchRay(@Nonnull BuilderSensorSearchRay builder, @Nonnull BuilderSupport support)`
- **ctor** `setTarget(cachedPosition)`
- **ctor** `setTarget(cachedPosition)`
- **method** `new Vector3d()`


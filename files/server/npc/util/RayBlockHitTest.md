# server/npc/util/RayBlockHitTest.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/RayBlockHitTest.java`

## Types

### class `RayBlockHitTest`

```java
public class RayBlockHitTest implements BlockIterator.BlockIteratorProcedure /* */
```

#### Fields

- `int blockId`
- `int blockSet`  
  _private_
- `WorldChunk chunk`  
  _private_
- `Vector3d direction`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `HeadRotation headRotationComponent`
- `Vector3d hitPosition`  
  _final_
- `short lastBlockRevision`  
  _private_
- `ModelComponent modelComponent`
- `Vector3d origin`  
  _final_
- `ThreadLocal<RayBlockHitTest> THREAD_LOCAL`  
  _final_
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `World world`  
  _private_
- `World world`
- `float yaw`

#### Methods / Constructors

- **method** `boolean accept(int x, int y, int z, double px, double py, double pz, double qx, double qy, double qz)`  
  _public_
- **ctor** `assign(Vector3d.MIN)`
- **ctor** `assign(x, y, z)`
- **ctor** `assign(yaw, pitch)`
- **ctor** `assign(Vector3d.MIN)`
- **method** `void clear()`  
  _public_
- **ctor** `equals(Vector3d.MIN)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getEyeHeight()`
- **method** `Vector3d getHitPosition()`  
  _public_
- **method** `short getLastBlockRevision()`  
  _public_
- **ctor** `getLocalChangeCounter()`
- **ctor** `getWorld()`
- **ctor** `getYaw()`
- **ctor** `if(this.chunk == null)`
- **method** `boolean init(@Nonnull Ref<EntityStore> ref, int blockSet, float pitch, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `iterate(this.origin, this.direction, range, this)`
- **method** `boolean run(double range)`  
  _public_
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d(Vector3d.MIN)`
- **ctor** `withInitial(RayBlockHitTest::new)`


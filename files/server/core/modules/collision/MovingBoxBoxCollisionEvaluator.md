# server/core/modules/collision/MovingBoxBoxCollisionEvaluator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/MovingBoxBoxCollisionEvaluator.java`

## Types

### class `MovingBoxBoxCollisionEvaluator`

```java
public class MovingBoxBoxCollisionEvaluator extends BlockContactData /* */ implements IBlockCollisionEvaluator /* */ implements IBlockCollisionEvaluator /* */
```

#### Fields

- `boolean checkForOnGround`  
  _protected_
- `Box collider`  
  _protected_
- `int COLLISION_INSIDE`  
  _final_
- `int COLLISION_OUTSIDE`  
  _final_
- `int COLLISION_TOUCH_MAX`  
  _final_
- `int COLLISION_TOUCH_MIN`  
  _final_
- `boolean computeOverlaps`  
  _private_
- `Collision1D cX`  
  _final_
- `Collision1D cY`  
  _final_
- `Collision1D cZ`  
  _final_
- `double dist`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `int kind`  
  _public_
- `double max`  
  _public_
- `double min`  
  _public_
- `double normal`  
  _public_
- `double p`  
  _public_
- `Vector3d pos`  
  _final_
- `double tEnter`  
  _public_
- `return this`
- `return this`
- `double tLeave`  
  _public_
- `boolean touching`  
  _protected_
- `boolean touching`  
  _public_
- `return true`
- `return true`
- `return true`
- `return true`
- `Vector3d v`  
  _final_
- `double v`  
  _public_

#### Methods / Constructors

- **ctor** `addScaled(this.v, this.collisionStart)`
- **ctor** `addScaled(this.v, this.collisionStart)`
- **ctor** `assign(pos)`
- **ctor** `assign(v)`
- **ctor** `assign(0.0D, 0.0D, 0.0D)`
- **ctor** `assign(this.cX.normal, 0.0D, 0.0D)`
- **ctor** `assign(0.0D, this.cY.normal, 0.0D)`
- **ctor** `assign(0.0D, 0.0D, this.cZ.normal)`
- **ctor** `assign(this.cX.normal, 0.0D, 0.0D)`
- **ctor** `assign(0.0D, this.cY.normal, 0.0D)`
- **ctor** `assign(0.0D, 0.0D, this.cZ.normal)`
- **ctor** `assign(this.pos)`
- **ctor** `assign(0.0D, this.cY.normal, 0.0D)`
- **ctor** `assign(this.pos)`
- **ctor** `assign(0.0D, this.cY.normal, 0.0D)`
- **ctor** `clamp(dist / this.v, 0.0D, 1.0D)`
- **method** `double clampPos(double v)`  
  _private_
- **method** `new Collision1D()`
- **method** `new Collision1D()`
- **method** `new Collision1D()`
- **ctor** `computeTouchOrOutside(max, dist, 2)`
- **ctor** `computeTouchOrOutside(min, dist, 3)`
- **method** `void computeTouchOrOutside(double border, double dist, int touchCode)`  
  _private_
- **method** `double getCollisionStart()`  
  _public_
- **ctor** `if(this.cX.kind == 1 && this.cY.kind == 1 && this.cZ.kind == 1)`
- **ctor** `if(this.cX.tLeave < this.collisionEnd)`
- **ctor** `if(this.cY.tLeave < this.collisionEnd)`
- **ctor** `if(this.cZ.tLeave < this.collisionEnd)`
- **ctor** `if(this.cX.kind == 0)`
- **ctor** `if(this.cY.kind == 0 && this.cY.tEnter > this.collisionStart)`
- **ctor** `if(this.cZ.kind == 0 && this.cZ.tEnter > this.collisionStart)`
- **ctor** `if(this.collisionStart > -1.7976931348623157E308D)`
- **ctor** `if(this.collisionStart > this.collisionEnd)`
- **ctor** `if(this.checkForOnGround && this.cY.kind == 3)`
- **ctor** `if(this.checkForOnGround && this.cY.kind == 3)`
- **ctor** `if(dist >= -1.0E-5D)`
- **ctor** `if(this.v < dist - 1.0E-5D)`
- **ctor** `if(dist <= 1.0E-5D)`
- **ctor** `if(this.v > dist + 1.0E-5D)`
- **ctor** `if(this.v < 0.0D)`
- **method** `else if(this.v > 0.0D)`
- **ctor** `if(this.v != 0.0D)`
- **ctor** `if(this.tEnter != 0.0D && this.tEnter < 1.0E-8D)`
- **method** `boolean isBoundingBoxColliding(@Nonnull Box blockBoundingBox, double x, double y, double z)`  
  _public_
- **method** `boolean isCheckForOnGround()`  
  _public_
- **method** `boolean isColliding(double min, double max)`
- **method** `boolean isComputeOverlaps()`  
  _public_
- **method** `boolean isTouching()`  
  _public_
- **ctor** `maxValue(this.cX.tEnter, this.cY.tEnter, this.cZ.tEnter)`
- **ctor** `minValue(this.cX.tLeave, this.cY.tLeave, this.cZ.tLeave)`
- **ctor** `minValue(this.cX.tLeave, this.cY.tLeave, this.cZ.tLeave)`
- **method** `public MovingBoxBoxCollisionEvaluator()`
- **ctor** `setBlockData(collisionConfig)`
- **method** `void setCheckForOnGround(boolean checkForOnGround)`  
  _public_
- **method** `MovingBoxBoxCollisionEvaluator setCollider(Box collider)`  
  _public_
- **method** `void setCollisionData(@Nonnull BlockCollisionData data, @Nonnull CollisionConfig collisionConfig, int hitboxIndex)`  
  _public_
- **method** `void setCollisionEnd(double collisionEnd)`  
  _public_
- **method** `void setComputeOverlaps(boolean computeOverlaps)`  
  _public_
- **ctor** `setDetailBoxIndex(hitboxIndex)`
- **ctor** `setEnd(this.collisionEnd, this.collisionNormal)`
- **method** `MovingBoxBoxCollisionEvaluator setMove(@Nonnull Vector3d pos, @Nonnull Vector3d v)`  
  _public_
- **ctor** `setStart(this.collisionPoint, this.collisionStart)`
- **method** `new Vector3d()`
- **method** `new Vector3d()`

### class `Collision1D`

```java
static class Collision1D
```

#### Fields

- `int COLLISION_INSIDE`  
  _final_
- `int COLLISION_OUTSIDE`  
  _final_
- `int COLLISION_TOUCH_MAX`  
  _final_
- `int COLLISION_TOUCH_MIN`  
  _final_
- `double dist`
- `return false`
- `return false`
- `int kind`  
  _public_
- `double max`  
  _public_
- `double min`  
  _public_
- `double normal`  
  _public_
- `double p`  
  _public_
- `double tEnter`  
  _public_
- `double tLeave`  
  _public_
- `boolean touching`  
  _public_
- `return true`
- `return true`
- `return true`
- `double v`  
  _public_

#### Methods / Constructors

- **ctor** `clamp(dist / this.v, 0.0D, 1.0D)`
- **method** `double clampPos(double v)`  
  _private_
- **ctor** `computeTouchOrOutside(max, dist, 2)`
- **ctor** `computeTouchOrOutside(min, dist, 3)`
- **method** `void computeTouchOrOutside(double border, double dist, int touchCode)`  
  _private_
- **ctor** `if(dist >= -1.0E-5D)`
- **ctor** `if(this.v < dist - 1.0E-5D)`
- **ctor** `if(dist <= 1.0E-5D)`
- **ctor** `if(this.v > dist + 1.0E-5D)`
- **ctor** `if(this.v < 0.0D)`
- **method** `else if(this.v > 0.0D)`
- **ctor** `if(this.v != 0.0D)`
- **ctor** `if(this.tEnter != 0.0D && this.tEnter < 1.0E-8D)`
- **method** `boolean isColliding(double min, double max)`


# server/core/modules/collision/BoxBlockIntersectionEvaluator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/BoxBlockIntersectionEvaluator.java`

## Types

### class `BoxBlockIntersectionEvaluator`

```java
public class BoxBlockIntersectionEvaluator extends BlockContactData /* */ implements IBlockCollisionEvaluator /* */ implements IBlockCollisionEvaluator /* */
```

#### Fields

- `Box box`  
  _protected_
- `int code`
- `return code`
- `int code`
- `return code`
- `int resultCode`  
  _protected_
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `boolean touchCeil`  
  _protected_
- `Vector3d worldUp`  
  _protected_

#### Methods / Constructors

- **ctor** `add(offset)`
- **ctor** `assign(box)`
- **ctor** `assign(pos)`
- **ctor** `assign(0.0D, 0.0D, 0.0D)`
- **method** `new Box()`
- **method** `public BoxBlockIntersectionEvaluator()`
- **ctor** `expand(radius)`
- **method** `BoxBlockIntersectionEvaluator expandBox(double radius)`  
  _public_
- **method** `Vector3d getWorldUp()`  
  _public_
- **ctor** `if(this.worldUp.y != 0.0D)`
- **method** `else if(this.worldUp.x != 0.0D)`
- **ctor** `intersectAABBs(this.collisionPoint.x, this.collisionPoint.y, this.collisionPoint.z, this.box, x, y, z, otherBox)`
- **ctor** `intersectAABBs(this.collisionPoint.x, this.collisionPoint.y, this.collisionPoint.z, this.box, x, y, z, otherBox)`
- **ctor** `intersectAABBs(this.collisionPoint.x, this.collisionPoint.y, this.collisionPoint.z, this.box, x, y, z, otherBox)`
- **method** `int intersectBox(@Nonnull Box otherBox, double x, double y, double z)`  
  _public_
- **method** `int intersectBoxComputeOnGround(@Nonnull Box otherBox, double x, double y, double z)`  
  _public_
- **method** `int intersectBoxComputeTouch(@Nonnull Box otherBox, double x, double y, double z)`  
  _public_
- **method** `boolean isBoxIntersecting(@Nonnull Box otherBox, double x, double y, double z)`  
  _public_
- **ctor** `isOverlapping(this.resultCode)`
- **method** `boolean isTouching()`  
  _public_
- **ctor** `isTouching(this.resultCode)`
- **method** `BoxBlockIntersectionEvaluator offsetPosition(@Nonnull Vector3d offset)`  
  _public_
- **ctor** `setBlockData(collisionConfig)`
- **method** `BoxBlockIntersectionEvaluator setBox(@Nonnull Box box)`  
  _public_
- **method** `BoxBlockIntersectionEvaluator setBox(@Nonnull Box box, @Nonnull Vector3d pos)`  
  _public_
- **method** `void setCollisionData(@Nonnull BlockCollisionData data, @Nonnull CollisionConfig collisionConfig, int hitboxIndex)`  
  _public_
- **ctor** `setDetailBoxIndex(hitboxIndex)`
- **ctor** `setEnd(this.collisionEnd, this.collisionNormal)`
- **method** `BoxBlockIntersectionEvaluator setPosition(@Nonnull Vector3d pos)`  
  _public_
- **ctor** `setPosition(pos)`
- **ctor** `setStart(this.collisionPoint, this.collisionStart)`
- **ctor** `setStartEnd(0.0D, 1.0D)`
- **method** `BoxBlockIntersectionEvaluator setStartEnd(double start, double end)`  
  _public_
- **method** `void setWorldUp(Vector3d worldUp)`  
  _public_
- **method** `boolean touchesCeil()`  
  _public_


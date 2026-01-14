# server/core/modules/entity/component/CollisionResultComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/component/CollisionResultComponent.java`

## Types

### class `CollisionResultComponent`

```java
public class CollisionResultComponent implements Component<EntityStore>
```

#### Fields

- `Vector3d collisionPositionOffset`  
  _final_
- `Vector3d collisionPositionOffsetCopy`  
  _final_
- `CollisionResult collisionResult`  
  _final_
- `Vector3d collisionStartPosition`  
  _final_
- `Vector3d collisionStartPositionCopy`  
  _final_
- `boolean pendingCollisionCheck`  
  _private_

#### Methods / Constructors

- **ctor** `assign(Vector3d.ZERO)`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `new CollisionResult(false, false)`
- **method** `public CollisionResultComponent()`
- **method** `public CollisionResultComponent(@Nonnull CollisionResultComponent other)`
- **method** `new CollisionResultComponent(this)`
- **method** `void consumePendingCollisionCheck()`  
  _public_
- **method** `Vector3d getCollisionPositionOffset()`  
  _public_
- **method** `Vector3d getCollisionPositionOffsetCopy()`  
  _public_
- **method** `CollisionResult getCollisionResult()`  
  _public_
- **ctor** `getCollisionResultComponentType()`
- **method** `Vector3d getCollisionStartPosition()`  
  _public_
- **method** `Vector3d getCollisionStartPositionCopy()`  
  _public_
- **method** `CollisionResultComponent> getComponentType()`
- **method** `boolean isPendingCollisionCheck()`  
  _public_
- **method** `void markPendingCollisionCheck()`  
  _public_
- **method** `void resetLocationChange()`  
  _public_
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`


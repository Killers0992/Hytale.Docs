# server/core/modules/collision/BlockContactData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/BlockContactData.java`

## Types

### class `BlockContactData`

```java
public class BlockContactData
```

#### Fields

- `double collisionEnd`  
  _protected_
- `Vector3d collisionNormal`  
  _final_
- `Vector3d collisionPoint`  
  _final_
- `double collisionStart`  
  _protected_
- `int damage`  
  _protected_
- `boolean isSubmergeFluid`  
  _protected_
- `boolean onGround`  
  _protected_
- `boolean overlapping`  
  _protected_

#### Methods / Constructors

- **method** `void assign(@Nonnull BlockContactData other)`  
  _public_
- **ctor** `assign(other, other.damage, other.isSubmergeFluid)`
- **method** `void assign(@Nonnull BlockContactData other, int damage, boolean isSubmergedFluid)`  
  _public_
- **ctor** `assign(other.collisionNormal)`
- **ctor** `assign(other.collisionPoint)`
- **method** `void clear()`  
  _public_
- **method** `double getCollisionEnd()`  
  _public_
- **method** `Vector3d getCollisionNormal()`  
  _public_
- **method** `Vector3d getCollisionPoint()`  
  _public_
- **method** `double getCollisionStart()`  
  _public_
- **method** `int getDamage()`  
  _public_
- **method** `boolean isOnGround()`  
  _public_
- **method** `boolean isOverlapping()`  
  _public_
- **method** `boolean isSubmergeFluid()`  
  _public_
- **ctor** `setDamageAndSubmerged(damage, isSubmergedFluid)`
- **method** `void setDamageAndSubmerged(int damage, boolean isSubmerge)`  
  _public_
- **method** `new Vector3d()`
- **method** `new Vector3d()`


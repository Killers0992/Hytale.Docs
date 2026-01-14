# server/core/modules/collision/EntityContactData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/EntityContactData.java`

## Types

### class `EntityContactData`

```java
public class EntityContactData
```

#### Fields

- `String collisionDetailName`  
  _protected_
- `double collisionEnd`  
  _protected_
- `Vector3d collisionPoint`  
  _final_
- `double collisionStart`  
  _protected_
- `Ref<EntityStore> entityReference`  
  _protected_

#### Methods / Constructors

- **method** `void assign(@Nonnull Vector3d position, double start, double end, Ref<EntityStore> entity, String collisionDetailName)`  
  _public_
- **ctor** `assign(position)`
- **method** `void clear()`  
  _public_
- **method** `String getCollisionDetailName()`  
  _public_
- **method** `double getCollisionEnd()`  
  _public_
- **method** `Vector3d getCollisionPoint()`  
  _public_
- **method** `double getCollisionStart()`  
  _public_
- **method** `Ref<EntityStore> getEntityReference()`  
  _public_
- **method** `new Vector3d()`


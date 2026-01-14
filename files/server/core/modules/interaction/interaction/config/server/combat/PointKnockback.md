# server/core/modules/interaction/interaction/config/server/combat/PointKnockback.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/combat/PointKnockback.java`

## Types

### class `PointKnockback`

```java
public class PointKnockback extends Knockback /* */
```

#### Fields

- `BuilderCodec<PointKnockback> CODEC`  
  _final_
- `Vector3d from`
- `int offsetX`  
  _protected_
- `int offsetZ`  
  _protected_
- `int rotateY`  
  _protected_
- `Vector3d vector`
- `float velocityY`  
  _protected_
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **ctor** `add(source)`
- **ctor** `build()`
- **method** `Vector3d calculateVector(@Nonnull Vector3d source, float yaw, @Nonnull Vector3d target)`  
  _public_
- **ctor** `if(this.offsetX != 0 || this.offsetZ != 0)`
- **ctor** `normalize()`
- **ctor** `rotateY(yaw * 57.295776F)`
- **ctor** `rotateY(this.rotateY)`
- **method** `new Vector3d(this.offsetX, 0.0D, this.offsetZ)`
- **method** `new Vector3d(x, y, z)`


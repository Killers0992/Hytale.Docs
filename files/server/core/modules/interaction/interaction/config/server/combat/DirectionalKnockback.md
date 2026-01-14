# server/core/modules/interaction/interaction/config/server/combat/DirectionalKnockback.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/combat/DirectionalKnockback.java`

## Types

### class `DirectionalKnockback`

```java
public class DirectionalKnockback extends Knockback /* */
```

#### Fields

- `BuilderCodec<DirectionalKnockback> CODEC`  
  _final_
- `Vector3d lookVector`
- `float relativeX`  
  _protected_
- `float relativeZ`  
  _protected_
- `Vector3d rotation`
- `Vector3d vector`
- `float velocityY`  
  _protected_
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **ctor** `add(rotation)`
- **ctor** `assign(lookVector)`
- **ctor** `build()`
- **method** `Vector3d calculateVector(@Nonnull Vector3d source, float yaw, @Nonnull Vector3d target)`  
  _public_
- **ctor** `if(this.relativeX != 0.0F || this.relativeZ != 0.0F)`
- **ctor** `normalize()`
- **ctor** `rotateY(yaw)`
- **ctor** `rotateY(yaw)`
- **ctor** `subtract(target)`
- **method** `String toString()`  
  _public_
- **method** `new Vector3d(0.0D, 0.0D, -1.0D)`
- **method** `new Vector3d(this.relativeX, 0.0D, this.relativeZ)`
- **method** `new Vector3d(x, y, z)`


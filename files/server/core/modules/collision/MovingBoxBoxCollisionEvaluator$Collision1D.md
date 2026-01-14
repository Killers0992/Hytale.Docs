# server/core/modules/collision/MovingBoxBoxCollisionEvaluator$Collision1D.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/MovingBoxBoxCollisionEvaluator$Collision1D.java`

## Types

### class `Collision1D`

```java
class Collision1D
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


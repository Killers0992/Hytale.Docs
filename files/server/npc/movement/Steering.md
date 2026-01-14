# server/npc/movement/Steering.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/Steering.java`

## Types

### class `Steering`

```java
public class Steering
```

#### Fields

- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `boolean hasPitch`  
  _private_
- `boolean hasRelativeTurnSpeed`  
  _private_
- `boolean hasRoll`  
  _private_
- `boolean hasTranslation`  
  _private_
- `boolean hasYaw`  
  _private_
- `double maxDistance`  
  _private_
- `Vector3d maxDistanceComponentSelector`  
  _private_
- `Steering NULL`  
  _final_
- `float pitch`  
  _private_
- `double relativeTurnSpeed`  
  _private_
- `int result`
- `return result`
- `float roll`  
  _private_
- `Steering steering`
- `long temp`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `Vector3d translation`  
  _final_
- `return true`
- `float yaw`  
  _private_

#### Methods / Constructors

- **method** `Steering assign(@Nonnull Steering other)`  
  _public_
- **ctor** `assign(other.translation)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(translation)`
- **ctor** `assign(x, y, z)`
- **ctor** `clear()`
- **method** `Steering clear()`  
  _public_
- **method** `void clearMaxDistance()`  
  _public_
- **method** `void clearMaxDistanceComponentSelector()`  
  _public_
- **method** `void clearPitch()`  
  _public_
- **method** `void clearRoll()`  
  _public_
- **ctor** `clearRotation()`
- **method** `Steering clearRotation()`  
  _public_
- **ctor** `clearTranslation()`
- **method** `Steering clearTranslation()`  
  _public_
- **method** `void clearYaw()`  
  _public_
- **ctor** `doubleToLongBits(this.maxDistance)`
- **method** `Steering ensureMinTranslation(double relativeSpeed)`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(steering.maxDistanceComponentSelector)`
- **method** `double getMaxDistance()`  
  _public_
- **method** `Vector3d getMaxDistanceComponentSelector()`  
  _public_
- **method** `float getPitch()`  
  _public_
- **method** `double getRelativeTurnSpeed()`  
  _public_
- **method** `float getRoll()`  
  _public_
- **method** `double getSpeed()`  
  _public_
- **method** `Vector3d getTranslation()`  
  _public_
- **method** `double getX()`  
  _public_
- **method** `double getY()`  
  _public_
- **method** `float getYaw()`  
  _public_
- **method** `double getZ()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **method** `boolean hasPitch()`  
  _public_
- **method** `boolean hasRoll()`  
  _public_
- **method** `boolean hasTranslation()`  
  _public_
- **method** `boolean hasYaw()`  
  _public_
- **ctor** `length()`
- **ctor** `scale(speedFactor)`
- **method** `Steering scaleTranslation(double speedFactor)`  
  _public_
- **ctor** `setLength(relativeSpeed)`
- **ctor** `setLength(relativeSpeed)`
- **method** `void setMaxDistance(double maxDistance)`  
  _public_
- **ctor** `setMaxDistance(Double.MAX_VALUE)`
- **method** `void setMaxDistanceComponentSelector(Vector3d maxDistanceComponentSelector)`  
  _public_
- **ctor** `setMaxDistanceComponentSelector(null)`
- **method** `Steering setPitch(float angle)`  
  _public_
- **method** `Steering setRelativeTurnSpeed(double relativeTurnSpeed)`  
  _public_
- **method** `Steering setRoll(float angle)`  
  _public_
- **method** `Steering setTranslation(@Nonnull Vector3d translation)`  
  _public_
- **method** `Steering setTranslation(double x, double y, double z)`  
  _public_
- **method** `Steering setTranslationRelativeSpeed(double relativeSpeed)`  
  _public_
- **method** `Steering setX(double value)`  
  _public_
- **method** `Steering setY(double value)`  
  _public_
- **method** `Steering setYaw(float angle)`  
  _public_
- **method** `Steering setZ(double value)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new Vector3d()`


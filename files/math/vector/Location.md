# math/vector/Location.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/vector/Location.java`

## Types

### class `Location`

```java
public class Location
```

#### Fields

- `Vector3i axisDirection`
- `return false`
- `return false`
- `return false`
- `float len`
- `Location location`
- `Vector3d position`  
  _protected_
- `int result`
- `return result`
- `Vector3f rotation`  
  _protected_
- `return true`
- `String world`  
  _protected_
- `float x`
- `float y`
- `float z`

#### Methods / Constructors

- **ctor** `cos(pitch)`
- **ctor** `cos(yaw)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(this.rotation, location.rotation)`
- **method** `Axis getAxis()`  
  _public_
- **method** `Vector3i getAxisDirection()`  
  _public_
- **method** `Vector3i getAxisDirection(float pitch, float yaw)`  
  _public_
- **ctor** `getAxisDirection()`
- **method** `Vector3d getDirection()`  
  _public_
- **method** `Vector3d getPosition()`  
  _public_
- **method** `Vector3f getRotation()`  
  _public_
- **method** `String getWorld()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **method** `new IllegalStateException("Pitch can't be NaN")`
- **method** `new IllegalStateException("Yaw can't be NaN")`
- **method** `public Location()`
- **method** `public Location(@Nonnull Vector3i position)`
- **method** `public Location(@Nullable String world, @Nonnull Vector3i position)`
- **method** `public Location(@Nonnull Vector3d position)`
- **method** `public Location(@Nullable String world, @Nonnull Vector3d position)`
- **method** `public Location(double x, double y, double z)`
- **method** `public Location(@Nullable String world, double x, double y, double z)`
- **method** `public Location(double x, double y, double z, float pitch, float yaw, float roll)`
- **method** `public Location(@Nullable String world, double x, double y, double z, float pitch, float yaw, float roll)`
- **method** `public Location(@Nonnull Vector3d position, @Nonnull Vector3f rotation)`
- **method** `public Location(@Nonnull Transform transform)`
- **method** `public Location(@Nullable String world, @Nonnull Transform transform)`
- **method** `public Location(@Nullable String world, @Nonnull Vector3d position, @Nonnull Vector3f rotation)`
- **method** `void setPosition(@Nonnull Vector3d position)`  
  _public_
- **method** `void setRotation(@Nonnull Vector3f rotation)`  
  _public_
- **method** `void setWorld(@Nullable String world)`  
  _public_
- **ctor** `sin(yaw)`
- **ctor** `sin(pitch)`
- **ctor** `this(world, transform.position, transform.rotation)`
- **method** `String toString()`  
  _public_
- **method** `Transform toTransform()`  
  _public_
- **method** `new Transform(this.position, this.rotation)`


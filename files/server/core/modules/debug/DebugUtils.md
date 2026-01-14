# server/core/modules/debug/DebugUtils.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/debug/DebugUtils.java`

## Types

### class `DebugUtils`

```java
public class DebugUtils
```

#### Fields

- `double adjustedLength`
- `double angleX`
- `double angleX`
- `double angleY`
- `double angleY`
- `Vector3f color`
- `Vector3d directionClone`
- `boolean DISPLAY_FORCES`  
  _static_
- `Vector3d forceClone`
- `Matrix4d matrix`
- `Matrix4d matrix`
- `Matrix4d matrix`
- `Matrix4d matrix`
- `Matrix4d matrix`
- `Matrix4d matrix`
- `Matrix4d matrix`
- `Matrix4d matrix`
- `return matrix`
- `Matrix4d matrix4d`
- `DisplayDebug packet`
- `DisplayDebug packet`
- `ClearDebugShapes packet`
- `Random random`
- `Matrix4d tmp`
- `Matrix4d tmp`

#### Methods / Constructors

- **method** `void add(@Nonnull World world, @Nonnull DebugShape shape, @Nonnull Matrix4d matrix, @Nonnull Vector3f color, float time, boolean fade)`  
  _static_
- **ctor** `add(world, DebugShape.Cylinder, matrix4d, color, time, fade)`
- **ctor** `add(world, DebugShape.Cone, matrix, color, time, fade)`
- **ctor** `add(world, DebugShape.Sphere, matrix, color, time, true)`
- **ctor** `add(world, DebugShape.Cone, matrix, color, time, true)`
- **ctor** `add(world, DebugShape.Cube, matrix, color, time, true)`
- **ctor** `add(world, DebugShape.Cylinder, matrix, color, time, true)`
- **method** `void addArrow(@Nonnull World world, @Nonnull Matrix4d baseMatrix, @Nonnull Vector3f color, double length, float time, boolean fade)`  
  _static_
- **method** `void addArrow(@Nonnull World world, @Nonnull Vector3d position, @Nonnull Vector3d direction, @Nonnull Vector3f color, float time, boolean fade)`  
  _static_
- **method** `void addCone(@Nonnull World world, @Nonnull Vector3d pos, @Nonnull Vector3f color, double scale, float time)`  
  _static_
- **method** `void addCube(@Nonnull World world, @Nonnull Vector3d pos, @Nonnull Vector3f color, double scale, float time)`  
  _static_
- **method** `void addCylinder(@Nonnull World world, @Nonnull Vector3d pos, @Nonnull Vector3f color, double scale, float time)`  
  _static_
- **method** `void addForce(@Nonnull World world, @Nonnull Vector3d position, @Nonnull Vector3d force, @Nullable VelocityConfig velocityConfig)`  
  _static_
- **method** `void addFrustum(@Nonnull World world, @Nonnull Matrix4d matrix, @Nonnull Matrix4d frustumProjection, @Nonnull Vector3f color, float time, boolean fade)`  
  _static_
- **method** `void addSphere(@Nonnull World world, @Nonnull Vector3d pos, @Nonnull Vector3f color, double scale, float time)`  
  _static_
- **ctor** `atan2(directionClone.z, directionClone.x)`
- **ctor** `atan2(forceClone.z, forceClone.x)`
- **method** `void clear(@Nonnull World world)`  
  _static_
- **method** `new ClearDebugShapes()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `identity()`
- **ctor** `identity()`
- **ctor** `identity()`
- **ctor** `if(adjustedLength > 0.0D)`
- **ctor** `if(velocityConfig == null || SplitVelocity.SHOULD_MODIFY_VELOCITY)`
- **ctor** `makeMatrix(pos, scale)`
- **ctor** `makeMatrix(pos, scale)`
- **ctor** `makeMatrix(pos, scale)`
- **ctor** `makeMatrix(pos, scale)`
- **method** `Matrix4d makeMatrix(@Nonnull Vector3d pos, double scale)`  
  _static_
- **method** `new Matrix4d(baseMatrix)`
- **method** `new Matrix4d(baseMatrix)`
- **method** `new Matrix4d()`
- **method** `new Matrix4d()`
- **method** `new Matrix4d()`
- **method** `new Matrix4d()`
- **method** `new Matrix4d()`
- **method** `new Random()`
- **ctor** `rotateAxis(angleY + 1.5707963267948966D, 0.0D, 1.0D, 0.0D, tmp)`
- **ctor** `rotateAxis(angleX, 1.0D, 0.0D, 0.0D, tmp)`
- **ctor** `rotateAxis(angleY + 1.5707963267948966D, 0.0D, 1.0D, 0.0D, tmp)`
- **ctor** `rotateAxis(angleX, 1.0D, 0.0D, 0.0D, tmp)`
- **ctor** `scale(0.10000000149011612D, adjustedLength, 0.10000000149011612D)`
- **ctor** `scale(0.30000001192092896D, 0.30000001192092896D, 0.30000001192092896D)`
- **ctor** `scale(scale, scale, scale)`
- **ctor** `translate(0.0D, adjustedLength * 0.5D, 0.0D)`
- **ctor** `translate(0.0D, adjustedLength + 0.15D, 0.0D)`
- **ctor** `translate(position)`
- **ctor** `translate(position)`
- **ctor** `translate(pos)`


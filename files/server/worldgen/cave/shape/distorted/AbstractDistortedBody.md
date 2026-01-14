# server/worldgen/cave/shape/distorted/AbstractDistortedBody.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/distorted/AbstractDistortedBody.java`

## Types

### class `AbstractDistortedBody`

```java
abstract class AbstractDistortedBody extends AbstractDistortedShape /* */
```

#### Fields

- `double dx`
- `double dx`
- `double dx`
- `double dy`
- `double dy`
- `double dz`
- `double dz`
- `double dz`
- `double nx`
- `double ny`
- `double nz`
- `Vector3d o`  
  _final_
- `double pitch`
- `CoordinateRotator rotation`  
  _final_
- `double scale`
- `Vector3d v`  
  _final_
- `double x1`
- `double x2`
- `double y1`
- `double y2`
- `double yaw`
- `double z1`
- `double z2`

#### Methods / Constructors

- **method** `public AbstractDistortedBody(@Nonnull Vector3d o, Vector3d v, double yaw, double pitch, double radiusX, double radiusY, double radiusZ)`
- **method** `private AbstractDistortedBody(@Nonnull Vector3d o, Vector3d v, @Nonnull CoordinateRotator rotation, double radiusX, double radiusY, double radiusZ)`
- **ctor** `asin(-ny)`
- **ctor** `atan2(nx, nz)`
- **method** `DistortedShape create(Vector3d origin, @Nonnull Vector3d direction, double length, double startWidth, double startHeight, double midWidth, double midHeight, double endWidth, double endHeight, GeneralNoise.InterpolationFunction interpolation)`  
  _public_
- **method** `return createShape(origin, direction, yaw, pitch, startWidth, startHeight, length, interpolation)`
- **method** `DistortedShape createShape(Vector3d param1Vector3d1, Vector3d param1Vector3d2, double param1Double1, double param1Double2, double param1Double3, double param1Double4, double param1Double5, GeneralNoise.InterpolationFunction param1InterpolationFunction)`  
  _abstract_
- **method** `double getCeiling(double x, double z, double centerY, double height)`  
  _public_
- **method** `Vector3d getEnd()`  
  _public_
- **method** `double getFloor(double x, double z, double centerY, double height)`  
  _public_
- **method** `double getHeight(int paramInt, double paramDouble1, double paramDouble2, double paramDouble3, double paramDouble4, CaveType paramCaveType, ShapeDistortion paramShapeDistortion)`  
  _abstract_
- **method** `return getHeight(caveSeed, x, z, t, centerY, caveType, distortion)`
- **method** `double getHeightAtProjection(int caveSeed, double x, double z, double t, double centerY, CaveType caveType, ShapeDistortion distortion)`  
  _public_
- **method** `Vector3d getStart()`  
  _public_
- **ctor** `length()`
- **ctor** `max(y1, y2)`
- **ctor** `maxValue(x1, x2)`
- **ctor** `maxValue(z1, z2)`
- **method** `double maxX(@Nonnull CoordinateRotator rotation, double radiusX, double radiusY, double radiusZ)`  
  _static_
- **method** `double maxY(@Nonnull CoordinateRotator rotation, double radiusX, double radiusY, double radiusZ)`  
  _static_
- **method** `double maxZ(@Nonnull CoordinateRotator rotation, double radiusX, double radiusY, double radiusZ)`  
  _static_
- **ctor** `rotateX(dx, 0.0D, dz)`
- **ctor** `rotateY(dx, -height, dz)`
- **ctor** `rotateY(dx, height, dz)`
- **ctor** `rotateZ(dx, 0.0D, dz)`

### class `Factory`

```java
abstract class Factory implements DistortedShape.Factory /* */
```

#### Fields

- `double nx`
- `double ny`
- `double nz`
- `double pitch`
- `double scale`
- `double yaw`

#### Methods / Constructors

- **ctor** `asin(-ny)`
- **ctor** `atan2(nx, nz)`
- **method** `DistortedShape create(Vector3d origin, @Nonnull Vector3d direction, double length, double startWidth, double startHeight, double midWidth, double midHeight, double endWidth, double endHeight, GeneralNoise.InterpolationFunction interpolation)`  
  _public_
- **method** `return createShape(origin, direction, yaw, pitch, startWidth, startHeight, length, interpolation)`
- **method** `DistortedShape createShape(Vector3d param1Vector3d1, Vector3d param1Vector3d2, double param1Double1, double param1Double2, double param1Double3, double param1Double4, double param1Double5, GeneralNoise.InterpolationFunction param1InterpolationFunction)`  
  _abstract_
- **ctor** `length()`


# server/worldgen/cave/shape/distorted/DistortedShape.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/distorted/DistortedShape.java`

## Types

### interface `DistortedShape`

```java
public interface DistortedShape extends IWorldBounds /* */
```

#### Fields

- `GeneralNoise.InterpolationFunction DEFAULT_INTERPOLATION`  
  _final_
- `double midHeight`
- `double midWidth`

#### Methods / Constructors

- **method** `DistortedShape create(Vector3d param1Vector3d1, Vector3d param1Vector3d2, double param1Double1, double param1Double2, double param1Double3, double param1Double4, double param1Double5, double param1Double6, double param1Double7, GeneralNoise.InterpolationFunction param1InterpolationFunction)`
- **method** `DistortedShape create(Vector3d origin, Vector3d direction, double length, double startWidth, double startHeight, double midWidth, double midHeight, double endWidth, double endHeight)`  
  _default_
- **method** `return create(origin, direction, length, startWidth, startHeight, midWidth, midHeight, endWidth, endHeight, DEFAULT_INTERPOLATION)`
- **method** `DistortedShape create(Vector3d origin, Vector3d direction, double length, double startWidth, double startHeight, double endWidth, double endHeight, GeneralNoise.InterpolationFunction interpolation)`  
  _default_
- **method** `return create(origin, direction, length, startWidth, startHeight, midWidth, midHeight, endWidth, endHeight, interpolation)`
- **method** `DistortedShape create(Vector3d origin, Vector3d direction, double length, double startWidth, double startHeight, double endWidth, double endHeight)`  
  _default_
- **method** `return create(origin, direction, length, startWidth, startHeight, endWidth, endHeight, DEFAULT_INTERPOLATION)`
- **method** `DistortedShape create(Vector3d origin, Vector3d direction, double length, double width, double height, GeneralNoise.InterpolationFunction interpolation)`  
  _default_
- **method** `return create(origin, direction, length, width, height, width, height, width, height, interpolation)`
- **method** `Vector3d getAnchor(Vector3d paramVector3d, double paramDouble1, double paramDouble2, double paramDouble3)`
- **method** `double getCeiling(double x, double z, double centerY, double height)`  
  _default_
- **method** `Vector3d getEnd()`
- **method** `double getFloor(double x, double z, double centerY, double height)`  
  _default_
- **method** `double getHeightAt(double paramDouble)`
- **method** `double getHeightAtProjection(int paramInt, double paramDouble1, double paramDouble2, double paramDouble3, double paramDouble4, CaveType paramCaveType, ShapeDistortion paramShapeDistortion)`
- **method** `double getProjection(double paramDouble1, double paramDouble2)`
- **method** `Vector3d getStart()`
- **method** `double getWidthAt(double paramDouble)`
- **method** `double getYAt(double paramDouble)`
- **method** `boolean hasGeometry()`  
  _default_
- **method** `boolean isValidProjection(double paramDouble)`

### interface `Factory`

```java
static interface Factory
```

#### Fields

- `GeneralNoise.InterpolationFunction DEFAULT_INTERPOLATION`  
  _final_
- `double midHeight`
- `double midWidth`

#### Methods / Constructors

- **method** `DistortedShape create(Vector3d param1Vector3d1, Vector3d param1Vector3d2, double param1Double1, double param1Double2, double param1Double3, double param1Double4, double param1Double5, double param1Double6, double param1Double7, GeneralNoise.InterpolationFunction param1InterpolationFunction)`
- **method** `DistortedShape create(Vector3d origin, Vector3d direction, double length, double startWidth, double startHeight, double midWidth, double midHeight, double endWidth, double endHeight)`  
  _default_
- **method** `return create(origin, direction, length, startWidth, startHeight, midWidth, midHeight, endWidth, endHeight, DEFAULT_INTERPOLATION)`
- **method** `DistortedShape create(Vector3d origin, Vector3d direction, double length, double startWidth, double startHeight, double endWidth, double endHeight, GeneralNoise.InterpolationFunction interpolation)`  
  _default_
- **method** `return create(origin, direction, length, startWidth, startHeight, midWidth, midHeight, endWidth, endHeight, interpolation)`
- **method** `DistortedShape create(Vector3d origin, Vector3d direction, double length, double startWidth, double startHeight, double endWidth, double endHeight)`  
  _default_
- **method** `return create(origin, direction, length, startWidth, startHeight, endWidth, endHeight, DEFAULT_INTERPOLATION)`
- **method** `DistortedShape create(Vector3d origin, Vector3d direction, double length, double width, double height, GeneralNoise.InterpolationFunction interpolation)`  
  _default_
- **method** `return create(origin, direction, length, width, height, width, height, width, height, interpolation)`


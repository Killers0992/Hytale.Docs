# server/worldgen/cave/shape/distorted/AbstractDistortedBody$Factory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/distorted/AbstractDistortedBody$Factory.java`

## Types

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
- **method** `DistortedShape createShape(Vector3d paramVector3d1, Vector3d paramVector3d2, double paramDouble1, double paramDouble2, double paramDouble3, double paramDouble4, double paramDouble5, GeneralNoise.InterpolationFunction paramInterpolationFunction)`  
  _abstract_
- **ctor** `length()`


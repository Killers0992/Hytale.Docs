# server/worldgen/cave/shape/distorted/AbstractDistortedExtrusion.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/distorted/AbstractDistortedExtrusion.java`

## Types

### class `AbstractDistortedExtrusion`

```java
abstract class AbstractDistortedExtrusion extends AbstractDistortedShape /* */
```

#### Fields

- `double alpha`
- `double dist2`
- `double height`
- `GeneralNoise.InterpolationFunction interpolation`  
  _final_
- `double width`
- `double width2`

#### Methods / Constructors

- **method** `public AbstractDistortedExtrusion(@Nonnull Vector3d o, @Nonnull Vector3d v, double width, double height, GeneralNoise.InterpolationFunction interpolation)`
- **ctor** `clamp(alpha, 0.0D, 1.0D)`
- **method** `double getDistanceSq(double paramDouble1, double paramDouble2, double paramDouble3)`  
  _abstract_
- **ctor** `getDistanceSq(x, z, t)`
- **ctor** `getHeightAt(t)`
- **method** `double getHeightAtProjection(int seed, double x, double z, double t, double centerY, @Nonnull CaveType caveType, @Nonnull ShapeDistortion distortion)`  
  _public_
- **method** `double getHeightComponent(double paramDouble1, double paramDouble2, double paramDouble3)`  
  _abstract_
- **ctor** `getHeightComponent(width, width2, dist2)`
- **ctor** `getWidthAt(t)`
- **ctor** `getWidthFactor(seed, x, z)`
- **ctor** `if(height == 0.0D)`
- **ctor** `interpolate(alpha)`
- **ctor** `super(o, v, width, height)`


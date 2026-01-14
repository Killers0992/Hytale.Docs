# server/worldgen/cave/shape/distorted/DistortedShape$Factory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/distorted/DistortedShape$Factory.java`

## Types

### interface `Factory`

```java
public interface Factory
```

#### Fields

- `GeneralNoise.InterpolationFunction DEFAULT_INTERPOLATION`  
  _final_
- `double midHeight`
- `double midWidth`

#### Methods / Constructors

- **method** `DistortedShape create(Vector3d paramVector3d1, Vector3d paramVector3d2, double paramDouble1, double paramDouble2, double paramDouble3, double paramDouble4, double paramDouble5, double paramDouble6, double paramDouble7, GeneralNoise.InterpolationFunction paramInterpolationFunction)`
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


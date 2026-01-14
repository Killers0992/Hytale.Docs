# server/worldgen/cave/shape/distorted/DistortedPipeShape$Factory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/distorted/DistortedPipeShape$Factory.java`

## Types

### class `Factory`

```java
public class Factory implements DistortedShape.Factory /* */
```

#### Fields

- `double compensation`
- `double maxHeight`
- `double maxWidth`
- `double scale`

#### Methods / Constructors

- **method** `DistortedShape create(@Nonnull Vector3d origin, @Nonnull Vector3d direction, double length, double startWidth, double startHeight, double midWidth, double midHeight, double endWidth, double endHeight, GeneralNoise.InterpolationFunction interpolation)`  
  _public_
- **method** `new DistortedPipeShape(origin, direction, startWidth, startHeight, midWidth, midHeight, endWidth, endHeight, maxWidth, maxHeight, compensation, interpolation)`
- **ctor** `getCompensationFactor(direction)`
- **ctor** `getHeightCompensation(compensation)`
- **ctor** `maxValue(startWidth, midWidth, endWidth)`
- **ctor** `maxValue(startHeight, midHeight, endHeight)`


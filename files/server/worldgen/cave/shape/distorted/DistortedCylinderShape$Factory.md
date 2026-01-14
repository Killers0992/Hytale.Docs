# server/worldgen/cave/shape/distorted/DistortedCylinderShape$Factory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/distorted/DistortedCylinderShape$Factory.java`

## Types

### class `Factory`

```java
public class Factory implements DistortedShape.Factory /* */
```

#### Fields

- `double comp`
- `double scale`

#### Methods / Constructors

- **method** `DistortedShape create(@Nonnull Vector3d origin, @Nonnull Vector3d direction, double length, double startWidth, double startHeight, double midWidth, double midHeight, double endWidth, double endHeight, GeneralNoise.InterpolationFunction interpolation)`  
  _public_
- **method** `new DistortedCylinderShape(origin, direction, startWidth, startHeight, midWidth, midHeight, endWidth, endHeight, interpolation)`
- **ctor** `getCompensationFactor(direction)`
- **ctor** `getHeightCompensation(comp)`


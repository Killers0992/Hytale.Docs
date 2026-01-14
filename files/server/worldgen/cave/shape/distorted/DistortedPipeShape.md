# server/worldgen/cave/shape/distorted/DistortedPipeShape.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/distorted/DistortedPipeShape.java`

## Types

### class `DistortedPipeShape`

```java
public class DistortedPipeShape extends DistortedCylinderShape
```

#### Fields

- `double compensation`  
  _final_
- `double compensation`
- `double fade`
- `double fade`
- `double maxHeight`
- `double maxWidth`
- `double scale`
- `return true`

#### Methods / Constructors

- **method** `DistortedShape create(@Nonnull Vector3d origin, @Nonnull Vector3d direction, double length, double startWidth, double startHeight, double midWidth, double midHeight, double endWidth, double endHeight, GeneralNoise.InterpolationFunction interpolation)`  
  _public_
- **method** `public DistortedPipeShape(@Nonnull Vector3d o, @Nonnull Vector3d v, double startWidth, double startHeight, double midWidth, double midHeight, double endWidth, double endHeight, double maxWidth, double maxHeight, double compensation, GeneralNoise.InterpolationFunction interpolation)`
- **method** `new DistortedPipeShape(origin, direction, startWidth, startHeight, midWidth, midHeight, endWidth, endHeight, maxWidth, maxHeight, compensation, interpolation)`
- **method** `return getCompensatedDim(t, this.startWidth, this.midWidth, this.endWidth, this.compensation, this.interpolation)`
- **method** `return getCompensatedDim(t, this.startHeight, this.midHeight, this.endHeight, this.compensation, this.interpolation)`
- **method** `double getCompensatedDim(double t, double startDim, double midDim, double endDim, double compensation, @Nonnull GeneralNoise.InterpolationFunction interpolation)`  
  _static_
- **ctor** `getCompensationFactor(direction)`
- **method** `double getHeightAt(double t)`  
  _public_
- **ctor** `getHeightCompensation(compensation)`
- **method** `double getWidthAt(double t)`  
  _public_
- **ctor** `if(t <= 0.0D)`
- **ctor** `if(t >= 1.0D)`
- **ctor** `if(t <= 0.5D)`
- **ctor** `interpolate(fade)`
- **ctor** `interpolate(fade)`
- **ctor** `interpolate(t * 2.0D)`
- **method** `boolean isValidProjection(double t)`  
  _public_
- **ctor** `lerp(startDim, startDim * fade, compensation)`
- **ctor** `lerp(endDim, endDim * fade, compensation)`
- **ctor** `lerpUnclamped(startDim, midDim, t)`
- **ctor** `lerpUnclamped(midDim, endDim, t)`
- **ctor** `maxValue(startWidth, midWidth, endWidth)`
- **ctor** `maxValue(startHeight, midHeight, endHeight)`
- **ctor** `super(o, v, startWidth, startHeight, midWidth, midHeight, endWidth, endHeight, maxWidth, maxHeight, interpolation)`
- **method** `String toString()`  
  _public_

### class `Factory`

```java
static class Factory implements DistortedShape.Factory /* */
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


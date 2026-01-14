# server/worldgen/cave/shape/distorted/DistortedCylinderShape.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/distorted/DistortedCylinderShape.java`

## Types

### class `DistortedCylinderShape`

```java
public class DistortedCylinderShape extends AbstractDistortedExtrusion /* */
```

#### Fields

- `double comp`
- `return endDim`
- `double endHeight`  
  _final_
- `double endWidth`  
  _final_
- `double midHeight`  
  _final_
- `double midWidth`  
  _final_
- `double ny`
- `Vector3d o`  
  _final_
- `double pitch`
- `double PITCH_COMPENSATION_MIN`  
  _final_
- `double PITCH_COMPENSATION_RANGE`  
  _final_
- `double radiusXZ`
- `double radiusY`
- `double scale`
- `return startDim`
- `double startHeight`  
  _final_
- `double startWidth`  
  _final_
- `double t`
- `return t`
- `Vector3d v`  
  _final_
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **ctor** `asin(-ny)`
- **ctor** `clone()`
- **method** `DistortedShape create(@Nonnull Vector3d origin, @Nonnull Vector3d direction, double length, double startWidth, double startHeight, double midWidth, double midHeight, double endWidth, double endHeight, GeneralNoise.InterpolationFunction interpolation)`  
  _public_
- **method** `public DistortedCylinderShape(@Nonnull Vector3d o, @Nonnull Vector3d v, double startWidth, double startHeight, double midWidth, double midHeight, double endWidth, double endHeight, GeneralNoise.InterpolationFunction interpolation)`
- **method** `public DistortedCylinderShape(@Nonnull Vector3d o, @Nonnull Vector3d v, double startWidth, double startHeight, double midWidth, double midHeight, double endWidth, double endHeight, double maxWidth, double maxHeight, GeneralNoise.InterpolationFunction interpolation)`
- **method** `new DistortedCylinderShape(origin, direction, startWidth, startHeight, midWidth, midHeight, endWidth, endHeight, interpolation)`
- **method** `Vector3d getAnchor(@Nonnull Vector3d vector, double t, double tv, double th)`  
  _public_
- **method** `double getCompensationFactor(@Nonnull Vector3d direction)`  
  _static_
- **ctor** `getCompensationFactor(direction)`
- **method** `return getDimAt(t, this.startWidth, this.midWidth, this.endWidth, this.interpolation)`
- **method** `return getDimAt(t, this.startHeight, this.midHeight, this.endHeight, this.interpolation)`
- **method** `double getDimAt(double t, double startDim, double midDim, double endDim, @Nonnull GeneralNoise.InterpolationFunction interpolation)`  
  _static_
- **method** `double getDistanceSq(double x, double z, double t)`  
  _public_
- **method** `Vector3d getEnd()`  
  _public_
- **ctor** `getHeightAt(t)`
- **method** `double getHeightAt(double t)`  
  _public_
- **method** `double getHeightCompensation(double factor)`  
  _static_
- **ctor** `getHeightCompensation(comp)`
- **method** `double getHeightComponent(double width, double width2, double dist2)`  
  _public_
- **ctor** `getPipeAnchor(vector, this.o, this.v, radiusXZ, radiusY, radiusXZ, t, tv, th)`
- **method** `double getProjection(double x, double z)`  
  _public_
- **method** `Vector3d getStart()`  
  _public_
- **ctor** `getWidthAt(t)`
- **method** `double getWidthAt(double t)`  
  _public_
- **method** `double getYAt(double t)`  
  _public_
- **ctor** `if(t <= 0.0D)`
- **method** `else if(t >= 1.0D)`
- **ctor** `if(t <= 0.5D)`
- **ctor** `interpolate(t * 2.0D)`
- **method** `boolean isValidProjection(double t)`  
  _public_
- **ctor** `length()`
- **ctor** `lerpUnclamped(startDim, midDim, t)`
- **ctor** `lerpUnclamped(midDim, endDim, t)`
- **ctor** `return(t > 0.0D && t < 1.0D)`
- **ctor** `super(o, v, maxWidth, maxHeight, interpolation)`
- **method** `String toString()`  
  _public_
- **method** `new Vector3d(x, y, z)`

### class `Factory`

```java
static class Factory implements DistortedShape.Factory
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


# server/worldgen/cave/shape/DistortedCaveNodeShape$DistortedCaveNodeShapeGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/DistortedCaveNodeShape$DistortedCaveNodeShapeGenerator.java`

## Types

### class `DistortedCaveNodeShapeGenerator`

```java
public class DistortedCaveNodeShapeGenerator implements CaveNodeShapeEnum.CaveNodeShapeGenerator /* */
```

#### Fields

- `Vector3d direction`
- `ShapeDistortion distortion`  
  _final_
- `double endHeight`
- `double endWidth`
- `IDoubleRange heightRange`  
  _final_
- `boolean inheritParentRadius`  
  _final_
- `GeneralNoise.InterpolationFunction interpolation`  
  _final_
- `double length`
- `IDoubleRange lengthRange`  
  _final_
- `double midHeight`
- `IDoubleRange midHeightRange`  
  _final_
- `double midWidth`
- `IDoubleRange midWidthRange`  
  _final_
- `Vector3d offset`
- `Vector3d origin`
- `return origin`
- `DistortedShape shape`
- `DistortedShape.Factory shapeFactory`  
  _final_
- `double startHeight`
- `double startWidth`
- `IDoubleRange widthRange`  
  _final_

#### Methods / Constructors

- **ctor** `add(offset)`
- **ctor** `add(offset)`
- **ctor** `clampPitch(pitch)`
- **ctor** `create(origin, direction, length, startWidth, startHeight, midWidth, midHeight, endWidth, endHeight, this.interpolation)`
- **method** `new DistortedCaveNodeShape(caveType, shape, this.distortion)`
- **method** `public DistortedCaveNodeShapeGenerator(DistortedShape.Factory shapeFactory, IDoubleRange widthRange, IDoubleRange heightRange, @Nullable IDoubleRange midWidthRange, @Nullable IDoubleRange midHeightRange, @Nullable IDoubleRange lengthRange, boolean inheritParentRadius, ShapeDistortion distortion, @Nullable GeneralNoise.InterpolationFunction interpolation)`
- **method** `CaveNodeShape generateCaveNodeShape(Random random, CaveType caveType, @Nullable CaveNode parentNode, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry, @Nonnull Vector3d position, float yaw, float pitch)`  
  _public_
- **ctor** `getDirection(yaw, pitch, length)`
- **method** `Vector3d getDirection(double yaw, double pitch, double length)`  
  _static_
- **ctor** `getEndHeight(parentNode, fallback, random)`
- **ctor** `getEndWidth(parentNode, fallback, random)`
- **ctor** `getLength(this.lengthRange, random)`
- **method** `double getLength(@Nullable IDoubleRange lengthRange, Random random)`  
  _static_
- **ctor** `getMiddleRadius(startWidth, endWidth, this.midWidthRange, random)`
- **ctor** `getMiddleRadius(startHeight, endHeight, this.midHeightRange, random)`
- **method** `double getMiddleRadius(double start, double end, @Nullable IDoubleRange range, Random random)`  
  _static_
- **ctor** `getOffset(parentNode, childEntry)`
- **ctor** `getOrigin(position, parentNode, childEntry)`
- **method** `Vector3d getOrigin(@Nonnull Vector3d origin, @Nullable CaveNode parentNode, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry)`  
  _static_
- **ctor** `getStartHeight(this.inheritParentRadius, parentNode, this.heightRange, random)`
- **method** `double getStartHeight(boolean inheritParentRadius, @Nullable CaveNode parentNode, @Nonnull IDoubleRange fallback, Random random)`  
  _static_
- **ctor** `getStartWidth(this.inheritParentRadius, parentNode, this.widthRange, random)`
- **method** `double getStartWidth(boolean inheritParentRadius, @Nullable CaveNode parentNode, @Nonnull IDoubleRange fallback, Random random)`  
  _static_
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `if(parentNode == null)`
- **ctor** `if(lengthRange == null)`
- **ctor** `if(length == 0.0D)`
- **ctor** `if(inheritParentRadius)`
- **ctor** `if(inheritParentRadius)`
- **ctor** `scale(length)`


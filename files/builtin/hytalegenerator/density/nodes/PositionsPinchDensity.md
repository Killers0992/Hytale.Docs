# builtin/hytalegenerator/density/nodes/PositionsPinchDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/PositionsPinchDensity.java`

## Types

### class `PositionsPinchDensity`

```java
public class PositionsPinchDensity extends Density /* */
```

#### Fields

- `Density.Context childContext`
- `Consumer<Vector3d> consumer`
- `double distance`
- `double distance`
- `boolean distanceNormalized`  
  _private_
- `int i`
- `Density input`  
  _private_
- `Vector3d max`
- `double maxDistance`  
  _private_
- `Vector3d min`
- `double normalizedDistance`
- `Double2DoubleFunction pinchCurve`  
  _private_
- `PositionProvider positions`  
  _private_
- `PositionProvider.Context positionsContext`
- `int possiblePointsSize`
- `< possiblePointsSize`
- `< possiblePointsSize`
- `Vector3d samplePoint`
- `double totalWeight`
- `ArrayList<Double> warpDistances`
- `Vector3d warpVector`
- `Vector3d warpVector`
- `Vector3d warpVector`
- `ArrayList<Vector3d> warpVectors`
- `double weight`
- `double weight`
- `ArrayList<Double> weights`

#### Methods / Constructors

- **ctor** `add(warpVector)`
- **ctor** `add(warpVector)`
- **ctor** `add(warpVector)`
- **ctor** `addScaled(samplePoint, -1.0D)`
- **ctor** `applyAsDouble(normalizedDistance)`
- **ctor** `applyAsDouble(distance)`
- **ctor** `clone()`
- **ctor** `Context()`
- **ctor** `Context(context)`
- **ctor** `distanceTo(samplePoint)`
- **ctor** `doubleValue()`
- **ctor** `for(i = 0; i < possiblePointsSize; i++)`
- **ctor** `for(i = 0; i < possiblePointsSize; i++)`
- **ctor** `get(i)`
- **ctor** `getFirst()`
- **ctor** `if(distance > this.maxDistance)`
- **ctor** `if(this.distanceNormalized)`
- **method** `new IllegalArgumentException()`
- **ctor** `positionsIn(positionsContext)`
- **method** `public PositionsPinchDensity(@Nullable Density input, @Nullable PositionProvider positions, @Nonnull Double2DoubleFunction pinchCurve, double maxDistance, boolean distanceNormalized)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **ctor** `process(context)`
- **ctor** `process(childContext)`
- **ctor** `process(context)`
- **ctor** `scale(weight)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **ctor** `setLength(radialDistance)`
- **ctor** `size()`
- **method** `new Vector3d(context.position.x - this.maxDistance, context.position.y - this.maxDistance, context.position.z - this.maxDistance)`
- **method** `new Vector3d(context.position.x + this.maxDistance, context.position.y + this.maxDistance, context.position.z + this.maxDistance)`


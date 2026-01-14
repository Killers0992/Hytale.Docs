# builtin/hytalegenerator/density/nodes/PositionsHorizontalPinchDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/PositionsHorizontalPinchDensity.java`

## Types

### class `PositionsHorizontalPinchDensity`

```java
public class PositionsHorizontalPinchDensity extends Density /* */
```

#### Fields

- `Cache cache`
- `Density.Context childContext`
- `Consumer<Vector3d> consumer`
- `double distance`
- `double distance`
- `boolean distanceNormalized`  
  _final_
- `boolean hasValue`
- `int i`
- `Density input`  
  _private_
- `int j`
- `Vector3d max`
- `double maxDistance`  
  _final_
- `Vector3d min`
- `double normalizedDistance`
- `Double2DoubleFunction pinchCurve`  
  _final_
- `Vector3d position`
- `Vector3d position`
- `PositionProvider positions`  
  _final_
- `PositionProvider.Context positionsContext`
- `double positionsMaxY`  
  _final_
- `double positionsMinY`  
  _final_
- `int possiblePointsSize`
- `< possiblePointsSize`
- `< possiblePointsSize`
- `Vector3d samplePoint`
- `WorkerIndexer.Data<Cache> threadData`  
  _final_
- `Vector3d totalWarpVector`
- `return totalWarpVector`
- `double totalWeight`
- `ArrayList<Double> warpDistances`
- `Vector3d warpVector`
- `Vector3d warpVector`
- `Vector3d warpVector`
- `Vector3d warpVector`
- `ArrayList<Vector3d> warpVectors`
- `double weight`
- `double weight`
- `ArrayList<Double> weights`
- `double x`
- `double z`

#### Methods / Constructors

- **ctor** `add(warpVector)`
- **ctor** `add(warpVector)`
- **ctor** `addScaled(samplePoint, -1.0D)`
- **ctor** `applyAsDouble(normalizedDistance)`
- **ctor** `applyAsDouble(distance)`
- **ctor** `calculateWarpVector(context)`
- **method** `Vector3d calculateWarpVector(@Nonnull Density.Context context)`  
  _public_
- **ctor** `clone()`
- **method** `new ConstantValueDensity(0.0D)`
- **ctor** `Context(context)`
- **ctor** `Context()`
- **ctor** `Data(threadCount, Cache::new)`
- **ctor** `distance(iteratedPosition.x, iteratedPosition.z, samplePoint.x, samplePoint.z)`
- **ctor** `doubleValue()`
- **ctor** `for(int i = 0; i < possiblePointsSize; i++)`
- **ctor** `for(int j = 0; j < possiblePointsSize; j++)`
- **ctor** `get(context.workerId)`
- **ctor** `get(j)`
- **ctor** `getFirst()`
- **ctor** `if(positionsMinY > positionsMaxY)`
- **ctor** `if(cache.x == context.position.x && cache.z == context.position.z && !cache.hasValue)`
- **ctor** `if(distance > this.maxDistance)`
- **ctor** `if(this.distanceNormalized)`
- **method** `new IllegalArgumentException()`
- **method** `public PositionsHorizontalPinchDensity(@Nonnull Density input, @Nonnull PositionProvider positions, @Nonnull Double2DoubleFunction pinchCurve, double maxDistance, boolean distanceNormalized, double positionsMinY, double positionsMaxY, int threadCount)`
- **ctor** `positionsIn(positionsContext)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **ctor** `process(childContext)`
- **ctor** `scale(weight)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **ctor** `setLength(radialDistance)`
- **ctor** `setY(0.0D)`
- **ctor** `size()`
- **method** `new Vector3d(warpVector.x + context.position.x, warpVector.y + context.position.y, warpVector.z + context.position.z)`
- **method** `new Vector3d(position.x - this.maxDistance, this.positionsMinY, position.z - this.maxDistance)`
- **method** `new Vector3d(position.x + this.maxDistance, this.positionsMaxY, position.z + this.maxDistance)`
- **method** `new Vector3d(0.0D, 0.0D, 0.0D)`
- **method** `new Vector3d()`

### class `Cache`

```java
static class Cache
```

#### Fields

- `boolean hasValue`
- `Vector3d warpVector`
- `double x`
- `double z`


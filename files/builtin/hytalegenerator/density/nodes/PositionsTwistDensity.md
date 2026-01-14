# builtin/hytalegenerator/density/nodes/PositionsTwistDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/PositionsTwistDensity.java`

## Types

### class `PositionsTwistDensity`

```java
public class PositionsTwistDensity extends Density /* */
```

#### Fields

- `Density.Context childContext`
- `Consumer<Vector3d> consumer`
- `Density.Context context1`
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
- `PositionProvider positions`  
  _private_
- `PositionProvider.Context positionsContext`
- `int possiblePointsSize`
- `< possiblePointsSize`
- `< possiblePointsSize`
- `Vector3d queryPosition`
- `Vector3d samplePoint`
- `double totalWeight`
- `Vector3d twistAxis`  
  _private_
- `Double2DoubleFunction twistCurve`  
  _private_
- `ArrayList<Double> warpDistances`
- `Vector3d warpVector`
- `Vector3d warpVector`
- `Vector3d warpVector`
- `ArrayList<Vector3d> warpVectors`
- `double weight`
- `double weight`
- `ArrayList<Double> weights`
- `boolean zeroPositionsY`  
  _private_

#### Methods / Constructors

- **ctor** `add(p)`
- **ctor** `add(warpVector)`
- **ctor** `add(warpVector)`
- **ctor** `add(warpVector)`
- **ctor** `applyAsDouble(normalizedDistance)`
- **ctor** `applyAsDouble(distance)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `Context(min, max, consumer, null, context.workerId)`
- **ctor** `Context(context)`
- **ctor** `Context(context)`
- **ctor** `distanceTo(queryPosition)`
- **ctor** `doubleValue()`
- **ctor** `for(i = 0; i < possiblePointsSize; i++)`
- **ctor** `for(i = 0; i < possiblePointsSize; i++)`
- **ctor** `get(i)`
- **ctor** `getFirst()`
- **ctor** `if(this.zeroPositionsY)`
- **ctor** `if(distance > this.maxDistance)`
- **ctor** `if(this.distanceNormalized)`
- **ctor** `if(this.distanceNormalized)`
- **method** `new IllegalArgumentException()`
- **ctor** `positionsIn(positionsContext)`
- **method** `public PositionsTwistDensity(@Nullable Density input, @Nullable PositionProvider positions, @Nonnull Double2DoubleFunction twistCurve, @Nonnull Vector3d twistAxis, double maxDistance, boolean distanceNormalized, boolean zeroPositionsY)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **ctor** `process(context)`
- **ctor** `process(context1)`
- **ctor** `process(childContext)`
- **ctor** `rotateAroundAxis(warpVector, this.twistAxis, twistAngle)`
- **ctor** `scale(weight)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **ctor** `size()`
- **ctor** `subtract(p)`
- **ctor** `subtract(samplePoint)`
- **method** `new Vector3d(0.0D, 1.0D, 0.0D)`
- **method** `new Vector3d(context.position.x - this.maxDistance, context.position.y - this.maxDistance, context.position.z - this.maxDistance)`
- **method** `new Vector3d(context.position.x + this.maxDistance, context.position.y + this.maxDistance, context.position.z + this.maxDistance)`


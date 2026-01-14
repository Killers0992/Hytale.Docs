# builtin/hytalegenerator/density/nodes/positions/PositionsDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/positions/PositionsDensity.java`

## Types

### class `PositionsDensity`

```java
public class PositionsDensity extends Density /* */
```

#### Fields

- `Vector3d closestPoint`
- `double[] distance`
- `DistanceFunction distanceFunction`  
  _final_
- `boolean[] hasClosestPoint`
- `Vector3d localPoint`
- `Vector3d max`
- `double maxDistance`  
  _final_
- `double maxDistanceRaw`  
  _final_
- `Vector3d min`
- `double newDistance`
- `PositionProvider positionProvider`  
  _final_
- `Consumer<Vector3d> positionsConsumer`
- `PositionProvider.Context positionsContext`
- `Vector3d previousClosestPoint`
- `ReturnType returnType`  
  _final_

#### Methods / Constructors

- **ctor** `add(this.maxDistance)`
- **ctor** `assign(closestPoint)`
- **ctor** `assign(providedPoint)`
- **method** `Double2DoubleFunction cellNoiseDistanceFunction(double maxDistance)`  
  _static_
- **ctor** `Context()`
- **ctor** `getDistance(localPoint)`
- **ctor** `if(this.maxDistanceRaw < newDistance)`
- **ctor** `if(newDistance < distance[0])`
- **method** `new IllegalArgumentException("negative distance")`
- **method** `public PositionsDensity(@Nonnull PositionProvider positionsField, @Nonnull ReturnType returnType, @Nonnull DistanceFunction distanceFunction, double maxDistance)`
- **ctor** `positionsIn(positionsContext)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `sqrt(distance[0])`
- **ctor** `sqrt(distance[1])`
- **ctor** `subtract(this.maxDistance)`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`


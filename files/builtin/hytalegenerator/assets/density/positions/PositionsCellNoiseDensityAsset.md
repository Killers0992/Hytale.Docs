# builtin/hytalegenerator/assets/density/positions/PositionsCellNoiseDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/positions/PositionsCellNoiseDensityAsset.java`

## Types

### class `PositionsCellNoiseDensityAsset`

```java
public class PositionsCellNoiseDensityAsset extends DensityAsset /* */
```

#### Fields

- `BuilderCodec<PositionsCellNoiseDensityAsset> CODEC`  
  _final_
- `DistanceFunction distanceFunction`
- `DistanceFunctionAsset distanceFunctionAsset`  
  _private_
- `double maxDistance`  
  _private_
- `PositionProviderAsset positionProviderAsset`  
  _private_
- `PositionProvider positionsField`
- `ReturnType returnType`
- `ReturnTypeAsset returnTypeAsset`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Density build(@Nonnull DensityAsset.Argument argument)`  
  _public_
- **ctor** `build(argument.parentSeed, argument.referenceBundle, argument.workerIndexer)`
- **ctor** `build(argument.parentSeed, this.maxDistance)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUpInputs()`
- **method** `new ConstantValueDensity(0.0D)`
- **method** `new CurveReturnTypeAsset()`
- **method** `new EuclideanDistanceFunctionAsset()`
- **method** `new ListPositionProviderAsset()`
- **method** `new PositionsDensity(positionsField, returnType, distanceFunction, this.maxDistance)`
- **ctor** `setMaxDistance(this.maxDistance)`


# builtin/hytalegenerator/assets/worldstructures/basic/BasicWorldStructureAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/worldstructures/basic/BasicWorldStructureAsset.java`

## Types

### class `BasicWorldStructureAsset`

```java
public class BasicWorldStructureAsset extends WorldStructureAsset /* */
```

#### Fields

- `BaseHeightContentFieldAsset bedAsset`
- `BaseHeightReference bedLayer`
- `BiomeType biome`
- `BiomeAsset biomeAsset`
- `BiomeAsset biomeAsset`
- `BiomeType> biomeAssetToBiomeType`
- `SimpleBiomeMap<Object> biomeMap`
- `BiomeRangeAsset[] biomeRangeAssets`  
  _private_
- `int biomeTransitionDistance`  
  _private_
- `SimpleNoiseCarta<BiomeType> carta`
- `BuilderCodec<BasicWorldStructureAsset> CODEC`  
  _final_
- `ContentFieldAsset contentFieldAsset`
- `ContentFieldAsset[] contentFieldAssets`  
  _private_
- `BiomeType defaultBiome`
- `BiomeAsset defaultBiomeAsset`
- `BiomeAsset defaultBiomeAsset`
- `String defaultBiomeId`  
  _private_
- `int defaultRadius`
- `DensityAsset densityAsset`  
  _private_
- `int i`
- `int maxBiomeEdgeDistance`  
  _private_
- `String name`
- `Density noise`
- `return null`
- `DoubleRange range`
- `ReferenceBundle referenceBundle`
- `double y`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build(argument.materialCache, argument.parentSeed, referenceBundle, argument.workerIndexer)`
- **ctor** `build(argument.materialCache, argument.parentSeed, referenceBundle, argument.workerIndexer)`
- **method** `BiomeMap buildBiomeMap(@Nonnull WorldStructureAsset.Argument argument)`  
  _public_
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **method** `new ConstantDensityAsset()`
- **ctor** `for(int i = this.contentFieldAssets.length - 1; i >= 0; i--)`
- **ctor** `for(BiomeRangeAsset asset : this.biomeRangeAssets)`
- **ctor** `for(ContentFieldAsset contentFieldAsset : this.contentFieldAssets)`
- **ctor** `for(BiomeRangeAsset asset : this.biomeRangeAssets)`
- **ctor** `get(biomeAsset)`
- **ctor** `getAsset(this.defaultBiomeId)`
- **ctor** `getAsset(this.defaultBiomeId)`
- **ctor** `getBiomeAsset()`
- **ctor** `getBiomeAsset()`
- **method** `int getBiomeTransitionDistance()`  
  _public_
- **method** `int getMaxBiomeEdgeDistance()`  
  _public_
- **ctor** `getName()`
- **ctor** `getRange()`
- **ctor** `getY()`
- **ctor** `if(contentFieldAsset instanceof BaseHeightContentFieldAsset)`
- **ctor** `if(defaultBiomeAsset == null)`
- **ctor** `if(biomeAsset == null)`
- **ctor** `if(defaultBiomeAsset != null)`
- **ctor** `max(1, this.biomeTransitionDistance / 2)`
- **ctor** `put(defaultBiomeAsset, defaultBiome)`
- **ctor** `put(biomeAsset, biome)`
- **ctor** `put(range, biome)`
- **method** `new ReferenceBundle()`
- **ctor** `setDefaultRadius(defaultRadius)`
- **method** `new SimpleNoiseCarta(noise, defaultBiome)`
- **ctor** `warning("Couldn't find Biome asset with id: " + this.defaultBiomeId)`


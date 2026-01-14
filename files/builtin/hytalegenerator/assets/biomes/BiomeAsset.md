# builtin/hytalegenerator/assets/biomes/BiomeAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/biomes/BiomeAsset.java`

## Types

### class `BiomeAsset`

```java
public class BiomeAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, BiomeAsset>>, Cleanable
```

#### Fields

- `SimpleBiomeType biome`
- `String biomeName`  
  _private_
- `BiomeAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `Density density`
- `Assignments distribution`
- `EnvironmentProviderAsset environmentProviderAsset`  
  _private_
- `EnvironmentProvider environments`
- `PropField field`
- `DensityAsset[] floatingFunctionNodeAssets`  
  _private_
- `String id`  
  _private_
- `MaterialProvider<Material> materialProvider`
- `MaterialProviderAsset materialProviderAsset`  
  _private_
- `PositionProvider positionProvider`
- `PropRuntimeAsset[] propRuntimeAssets`  
  _private_
- `BiomeAsset>> STORE`
- `return STORE`
- `TerrainAsset terrainAsset`  
  _private_
- `TintProviderAsset tintProviderAsset`  
  _private_
- `TintProvider tints`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `addPropFieldTo(field)`
- **ctor** `build()`
- **method** `BiomeType build(@Nonnull MaterialCache materialCache, @Nonnull SeedBox parentSeed, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`  
  _public_
- **ctor** `buildDensity(parentSeed, referenceBundle, workerIndexer)`
- **ctor** `buildPositionProvider(parentSeed, referenceBundle, workerIndexer)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **method** `new ConstantEnvironmentProviderAsset()`
- **method** `new ConstantMaterialProviderAsset()`
- **method** `new ConstantTintProviderAsset()`
- **method** `new DensityTerrainAsset()`
- **ctor** `for(PropRuntimeAsset propRuntimeAsset : this.propRuntimeAssets)`
- **ctor** `for(DensityAsset densityAsset : this.floatingFunctionNodeAssets)`
- **ctor** `for(PropRuntimeAsset fieldAsset : this.propRuntimeAssets)`
- **method** `BiomeAsset>> getAssetStore()`
- **ctor** `getAssetStore(BiomeAsset.class)`
- **method** `String getBiomeName()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `if(this.environmentProviderAsset != null)`
- **ctor** `if(this.tintProviderAsset != null)`
- **ctor** `noEnvironmentProvider()`
- **ctor** `noTintProvider()`
- **method** `new SimpleBiomeType(this.biomeName, density, materialProvider, environments, tints)`


# builtin/hytalegenerator/assets/materialproviders/MaterialProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/MaterialProviderAsset.java`

## Types

### class `MaterialProviderAsset`

```java
abstract class MaterialProviderAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, MaterialProviderAsset>>
```

#### Fields

- `BuilderCodec<MaterialProviderAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `MaterialProviderAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `MaterialProviderAsset[] EMPTY_INPUTS`  
  _final_
- `MaterialProviderAsset> exportedNodes`
- `String exportName`  
  _private_
- `String id`  
  _private_
- `MaterialCache materialCache`  
  _public_
- `SeedBox parentSeed`  
  _public_
- `ReferenceBundle referenceBundle`  
  _public_
- `boolean skip`  
  _private_
- `WorkerIndexer workerIndexer`  
  _public_

#### Methods / Constructors

- **method** `new Argument(argument.parentSeed, materialCache, argument.referenceBundle, argument.workerIndexer)`
- **method** `new Argument(argument.parentSeed, argument.materialCache, argument.referenceBundle, argument.workerIndexer)`
- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull MaterialCache materialCache, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`
- **method** `Argument argumentFrom(@Nonnull DensityAsset.Argument argument, @Nonnull MaterialCache materialCache)`  
  _static_
- **method** `Argument argumentFrom(@Nonnull PropAsset.Argument argument)`  
  _static_
- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `MaterialProvider<Material> build(@Nonnull Argument paramArgument)`  
  _abstract_
- **method** `void cleanUp()`  
  _public_
- **ctor** `fine("Registered imported node asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **ctor** `get(name)`
- **method** `MaterialProviderAsset getExportedAsset(@Nonnull String name)`  
  _static_
- **method** `String getId()`  
  _public_
- **ctor** `put(asset.exportName, asset)`
- **method** `boolean skip()`  
  _public_
- **ctor** `warning("Duplicate export name for asset: " + asset.exportName)`

### class `Argument`

```java
static class Argument
```

#### Fields

- `MaterialCache materialCache`  
  _public_
- `SeedBox parentSeed`  
  _public_
- `ReferenceBundle referenceBundle`  
  _public_
- `WorkerIndexer workerIndexer`  
  _public_

#### Methods / Constructors

- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull MaterialCache materialCache, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`


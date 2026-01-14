# builtin/hytalegenerator/assets/environmentproviders/EnvironmentProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/environmentproviders/EnvironmentProviderAsset.java`

## Types

### class `EnvironmentProviderAsset`

```java
abstract class EnvironmentProviderAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, EnvironmentProviderAsset>>
```

#### Fields

- `BuilderCodec<EnvironmentProviderAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `EnvironmentProviderAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `EnvironmentProviderAsset> exportedNodes`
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

- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull MaterialCache materialCache, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`
- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `EnvironmentProvider build(@Nonnull Argument paramArgument)`  
  _abstract_
- **method** `void cleanUp()`  
  _public_
- **method** `new ConstantEnvironmentProviderAsset()`
- **ctor** `fine("Registered imported node asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **ctor** `get(name)`
- **method** `EnvironmentProviderAsset getExportedAsset(@Nonnull String name)`  
  _static_
- **method** `EnvironmentProviderAsset getFallbackAsset()`  
  _static_
- **method** `String getId()`  
  _public_
- **method** `boolean isSkipped()`  
  _public_
- **ctor** `put(asset.exportName, asset)`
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


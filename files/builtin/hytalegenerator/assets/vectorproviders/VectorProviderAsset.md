# builtin/hytalegenerator/assets/vectorproviders/VectorProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/vectorproviders/VectorProviderAsset.java`

## Types

### class `VectorProviderAsset`

```java
abstract class VectorProviderAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, VectorProviderAsset>>
```

#### Fields

- `BuilderCodec<VectorProviderAsset> ABSTRACT_CODEC`  
  _final_
- `VectorProviderAsset asset`  
  _public_
- `VectorProvider builtInstance`  
  _public_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `VectorProviderAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `Exported exported`
- `ExportedVectorProviderAsset exportedAsset`
- `Exported> exportedNodes`
- `String exportName`  
  _protected_
- `String id`  
  _private_
- `SeedBox parentSeed`  
  _public_
- `ReferenceBundle referenceBundle`  
  _public_
- `boolean singleInstance`  
  _public_
- `boolean skip`  
  _protected_
- `WorkerIndexer workerIndexer`  
  _public_

#### Methods / Constructors

- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`
- **method** `public Argument(@Nonnull DensityAsset.Argument argument)`
- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `VectorProvider build(@Nonnull Argument paramArgument)`  
  _abstract_
- **method** `void cleanUp()`  
  _public_
- **method** `new Exported()`
- **ctor** `fine("Registered imported node asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **ctor** `get(name)`
- **method** `Exported getExportedAsset(@Nonnull String name)`  
  _static_
- **method** `String getId()`  
  _public_
- **ctor** `if(asset instanceof ExportedVectorProviderAsset)`
- **ctor** `isSingleInstance()`
- **method** `boolean isSkipped()`  
  _public_
- **ctor** `put(asset.exportName, exported)`
- **ctor** `warning("Duplicate export name for asset: " + asset.exportName)`

### class `Exported`

```java
static class Exported
```

#### Fields

- `VectorProviderAsset asset`  
  _public_
- `VectorProvider builtInstance`  
  _public_
- `boolean singleInstance`  
  _public_

### class `Argument`

```java
static class Argument
```

#### Fields

- `SeedBox parentSeed`  
  _public_
- `ReferenceBundle referenceBundle`  
  _public_
- `WorkerIndexer workerIndexer`  
  _public_

#### Methods / Constructors

- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`
- **method** `public Argument(@Nonnull DensityAsset.Argument argument)`


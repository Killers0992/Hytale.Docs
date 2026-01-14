# builtin/hytalegenerator/assets/positionproviders/PositionProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/positionproviders/PositionProviderAsset.java`

## Types

### class `PositionProviderAsset`

```java
abstract class PositionProviderAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, PositionProviderAsset>>
```

#### Fields

- `BuilderCodec<PositionProviderAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `PositionProviderAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `PositionProviderAsset> exportedNodes`
- `String exportName`  
  _private_
- `String id`  
  _private_
- `SeedBox parentSeed`  
  _public_
- `ReferenceBundle referenceBundle`  
  _public_
- `boolean skip`  
  _private_
- `WorkerIndexer workerIndexer`  
  _public_

#### Methods / Constructors

- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`
- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `PositionProvider build(@Nonnull Argument paramArgument)`  
  _abstract_
- **method** `void cleanUp()`  
  _public_
- **ctor** `fine("Registered imported position provider asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **ctor** `get(name)`
- **method** `PositionProviderAsset getExportedAsset(@Nonnull String name)`  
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

- `SeedBox parentSeed`  
  _public_
- `ReferenceBundle referenceBundle`  
  _public_
- `WorkerIndexer workerIndexer`  
  _public_

#### Methods / Constructors

- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`


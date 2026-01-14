# builtin/hytalegenerator/assets/patterns/PatternAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/patterns/PatternAsset.java`

## Types

### class `PatternAsset`

```java
abstract class PatternAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, PatternAsset>>
```

#### Fields

- `BuilderCodec<PatternAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `PatternAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `PatternAsset> exportedNodes`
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

- **method** `new Argument(argument.parentSeed, argument.materialCache, argument.referenceBundle, argument.workerIndexer)`
- **method** `new Argument(argument.parentSeed, argument.materialCache, argument.referenceBundle, argument.workerIndexer)`
- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull MaterialCache materialCache, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`
- **method** `Argument argumentFrom(@Nonnull DirectionalityAsset.Argument argument)`  
  _static_
- **method** `Argument argumentFrom(@Nonnull PropAsset.Argument argument)`  
  _static_
- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `Pattern build(@Nonnull Argument paramArgument)`  
  _abstract_
- **method** `void cleanUp()`  
  _public_
- **ctor** `fine("Registered imported node asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **ctor** `get(name)`
- **method** `PatternAsset getExportedAsset(@Nonnull String name)`  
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


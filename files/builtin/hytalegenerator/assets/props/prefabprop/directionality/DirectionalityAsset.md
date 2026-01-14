# builtin/hytalegenerator/assets/props/prefabprop/directionality/DirectionalityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/props/prefabprop/directionality/DirectionalityAsset.java`

## Types

### class `DirectionalityAsset`

```java
abstract class DirectionalityAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, DirectionalityAsset>>
```

#### Fields

- `BuilderCodec<DirectionalityAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `DirectionalityAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `DirectionalityAsset> exportedNodes`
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
- `WorkerIndexer workerIndexer`  
  _public_

#### Methods / Constructors

- **method** `new Argument(argument.parentSeed, argument.materialCache, argument.referenceBundle, argument.workerIndexer)`
- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull MaterialCache materialCache, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`
- **method** `Argument argumentFrom(@Nonnull PropAsset.Argument argument)`  
  _static_
- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `Directionality build(@Nonnull Argument paramArgument)`  
  _abstract_
- **method** `void cleanUp()`  
  _public_
- **ctor** `fine("Registered imported position provider asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **ctor** `get(name)`
- **method** `DirectionalityAsset getExportedAsset(@Nonnull String name)`  
  _static_
- **method** `String getId()`  
  _public_
- **ctor** `put(asset.exportName, asset)`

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


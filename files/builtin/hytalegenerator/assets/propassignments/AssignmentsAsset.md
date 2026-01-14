# builtin/hytalegenerator/assets/propassignments/AssignmentsAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/propassignments/AssignmentsAsset.java`

## Types

### class `AssignmentsAsset`

```java
abstract class AssignmentsAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, AssignmentsAsset>>
```

#### Fields

- `BuilderCodec<AssignmentsAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `AssignmentsAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `AssignmentsAsset> exportedNodes`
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
- `int runtime`  
  _public_
- `boolean skip`  
  _private_
- `WorkerIndexer workerIndexer`  
  _public_

#### Methods / Constructors

- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull MaterialCache materialCache, @Nonnull ReferenceBundle referenceBundle, int runtime, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`
- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `Assignments build(@Nonnull Argument paramArgument)`  
  _abstract_
- **method** `void cleanUp()`  
  _public_
- **ctor** `fine("Registered imported position provider asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **ctor** `get(name)`
- **method** `AssignmentsAsset getExportedAsset(@Nonnull String name)`  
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
- `int runtime`  
  _public_
- `WorkerIndexer workerIndexer`  
  _public_

#### Methods / Constructors

- **method** `public Argument(@Nonnull SeedBox parentSeed, @Nonnull MaterialCache materialCache, @Nonnull ReferenceBundle referenceBundle, int runtime, @Nonnull WorkerIndexer workerIndexer)`
- **method** `public Argument(@Nonnull Argument argument)`


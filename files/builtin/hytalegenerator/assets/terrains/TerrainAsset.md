# builtin/hytalegenerator/assets/terrains/TerrainAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/terrains/TerrainAsset.java`

## Types

### class `TerrainAsset`

```java
abstract class TerrainAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, TerrainAsset>>
```

#### Fields

- `BuilderCodec<TerrainAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `TerrainAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `TerrainAsset[] EMPTY_INPUTS`  
  _final_
- `String id`  
  _private_
- `TerrainAsset[] inputs`  
  _private_
- `boolean skip`  
  _private_

#### Methods / Constructors

- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `Density buildDensity(@Nonnull SeedBox paramSeedBox, @Nonnull ReferenceBundle paramReferenceBundle, @Nonnull WorkerIndexer paramWorkerIndexer)`  
  _abstract_
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `String getId()`  
  _public_


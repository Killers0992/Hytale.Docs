# builtin/hytalegenerator/assets/props/prefabprop/PrefabPropAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/props/prefabprop/PrefabPropAsset.java`

## Types

### class `PrefabPropAsset`

```java
public class PrefabPropAsset extends PropAsset /* */
```

#### Fields

- `BlockMask blockMask`
- `BlockMaskAsset blockMaskAsset`  
  _private_
- `BuilderCodec<PrefabPropAsset> CODEC`  
  _final_
- `WeightedPathAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `Directionality directionality`
- `DirectionalityAsset directionalityAsset`  
  _private_
- `Path fullPath`
- `String id`  
  _private_
- `boolean legacyPath`  
  _private_
- `boolean loadEntities`  
  _private_
- `boolean moldChildren`  
  _private_
- `PrefabMoldingConfiguration moldingConfiguration`
- `MoldingDirection moldingDirection`
- `MoldingDirection moldingDirectionName`  
  _private_
- `Pattern moldingPattern`
- `PatternAsset moldingPatternAsset`  
  _private_
- `Scanner moldingScanner`
- `ScannerAsset moldingScannerAsset`  
  _private_
- `String msg`
- `return null`
- `return null`
- `String path`  
  _private_
- `List<PrefabBuffer> pathPrefabs`
- `List<PrefabBuffer> pathPrefabs`
- `return pathPrefabs`
- `WeightedMap<List<PrefabBuffer>> prefabWeightedMap`
- `Scanner scanner`
- `ScannerAsset scannerAsset`  
  _private_
- `MaterialCache voxelCache`
- `double weight`  
  _private_
- `WeightedPathAsset[] weightedPrefabPathAssets`  
  _private_

#### Methods / Constructors

- **ctor** `add(pathPrefabs, pathAsset.weight)`
- **method** `new BlockMask()`
- **method** `new BlockMaskAsset()`
- **ctor** `build()`
- **method** `Prop build(@Nonnull PropAsset.Argument argument)`  
  _public_
- **ctor** `build(voxelCache)`
- **ctor** `build()`
- **ctor** `catch(Exception e)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **method** `new ConstantPatternAsset()`
- **ctor** `for(WeightedPathAsset pathAsset : this.weightedPrefabPathAssets)`
- **method** `String getId()`  
  _public_
- **ctor** `if(pathPrefabs != null)`
- **ctor** `if(this.blockMaskAsset == null)`
- **ctor** `if(moldingDirection == MoldingDirection.DOWN || moldingDirection == MoldingDirection.UP)`
- **ctor** `if(this.legacyPath)`
- **ctor** `loadAllPrefabBuffersUnder(fullPath, pathPrefabs)`
- **ctor** `loadPrefabBuffersFrom(pathAsset.path)`
- **method** `List<PrefabBuffer> loadPrefabBuffersFrom(@Nonnull String path)`  
  _private_
- **ctor** `log("This prefab path contains no prefabs: " + path)`
- **ctor** `none()`
- **ctor** `noProp()`
- **ctor** `noProp()`
- **method** `new OriginScannerAsset()`
- **method** `new OriginScannerAsset()`
- **method** `new PrefabMoldingConfiguration(moldingScanner, moldingPattern, moldingDirection, this.moldChildren)`
- **method** `new PrefabProp(prefabWeightedMap, scanner, directionality, voxelCache, blockMask, moldingConfiguration, this::loadPrefabBuffersFrom, argument.parentSeed, this.loadEntities)`
- **ctor** `resolve("Server")`
- **ctor** `resolve("Prefabs")`
- **ctor** `resolve("Prefabs")`
- **ctor** `resolve(path)`
- **ctor** `severe(msg)`
- **method** `new StaticDirectionalityAsset()`
- **method** `new WeightedMap()`

### class `WeightedPathAsset`

```java
static class WeightedPathAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, WeightedPathAsset>> /* */
```

#### Fields

- `WeightedPathAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `String path`  
  _private_
- `double weight`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `String getId()`  
  _public_


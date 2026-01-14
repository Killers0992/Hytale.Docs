# builtin/hytalegenerator/assets/props/ClusterPropAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/props/ClusterPropAsset.java`

## Types

### class `ClusterPropAsset`

```java
public class ClusterPropAsset extends PropAsset /* */
```

#### Fields

- `BuilderCodec<ClusterPropAsset> CODEC`  
  _final_
- `WeightedPropAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `CurveAsset distanceCurve`  
  _private_
- `String id`  
  _private_
- `int intSeed`
- `Pattern pattern`
- `PatternAsset patternAsset`  
  _private_
- `PropAsset propAsset`  
  _private_
- `int range`  
  _private_
- `Scanner scanner`
- `ScannerAsset scannerAsset`  
  _private_
- `String seed`  
  _private_
- `double weight`  
  _private_
- `WeightedMap<Prop> weightedMap`
- `WeightedPropAsset[] weightedPropAssets`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Prop build(@Nonnull PropAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantCurveAsset()`
- **method** `new ConstantPatternAsset()`
- **ctor** `for(WeightedPropAsset entry : this.weightedPropAssets)`
- **ctor** `for(WeightedPropAsset weightedPropAsset : this.weightedPropAssets)`
- **method** `String getId()`  
  _public_
- **ctor** `intValue()`
- **ctor** `noProp()`
- **method** `new OriginScannerAsset()`
- **method** `new WeightedMap()`

### class `WeightedPropAsset`

```java
static class WeightedPropAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, WeightedPropAsset>> /* */
```

#### Fields

- `WeightedPropAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `PropAsset propAsset`  
  _private_
- `double weight`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `String getId()`  
  _public_


# builtin/hytalegenerator/assets/density/MultiMixDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/MultiMixDensityAsset.java`

## Types

### class `MultiMixDensityAsset`

```java
public class MultiMixDensityAsset extends DensityAsset /* */
```

#### Fields

- `BuilderCodec<MultiMixDensityAsset> CODEC`  
  _final_
- `KeyAsset> CODEC`
- `MultiMixDensity.Key currentKey`
- `AssetExtraInfo.Data data`  
  _private_
- `Density density`
- `int densityIndex`  
  _private_
- `List<Density> densityInputs`
- `int i`
- `String id`  
  _private_
- `Density influenceDensity`
- `KeyAsset[] keyAssets`  
  _private_
- `ArrayList<MultiMixDensity.Key> keys`
- `int NO_DENSITY_INDEX`  
  _final_
- `MultiMixDensity.Key previousKey`
- `double value`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Density build(@Nonnull DensityAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **ctor** `buildInputs(argument, true)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUpInputs()`
- **method** `new ConstantValueDensity(0.0D)`
- **method** `new ConstantValueDensity(0.0D)`
- **method** `new ConstantValueDensity(0.0D)`
- **ctor** `density()`
- **ctor** `for(KeyAsset keyAsset : this.keyAssets)`
- **ctor** `for(i = 1; i < keys.size()`
- **ctor** `for(i = 0; i < keys.size()`
- **ctor** `get(keyAsset.densityIndex)`
- **ctor** `get(i - 1)`
- **ctor** `get(i)`
- **method** `String getId()`  
  _public_
- **ctor** `getLast()`
- **ctor** `if(keyAsset.densityIndex <= 0)`
- **method** `new MultiMixDensity(keys, influenceDensity)`
- **ctor** `remove(i)`
- **ctor** `remove(i)`
- **ctor** `remove(i)`
- **ctor** `remove(i)`
- **ctor** `trimToSize()`

### class `KeyAsset`

```java
static class KeyAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, KeyAsset>> /* */
```

#### Fields

- `KeyAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `int densityIndex`  
  _private_
- `String id`  
  _private_
- `int NO_DENSITY_INDEX`  
  _final_
- `double value`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `String getId()`  
  _public_


# builtin/hytalegenerator/assets/materialproviders/WeightedMaterialProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/WeightedMaterialProviderAsset.java`

## Types

### class `WeightedMaterialProviderAsset`

```java
public class WeightedMaterialProviderAsset extends MaterialProviderAsset /* */
```

#### Fields

- `BuilderCodec<WeightedMaterialProviderAsset> CODEC`  
  _final_
- `WeightedMaterialAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `MaterialProviderAsset materialProviderAsset`  
  _private_
- `String seed`  
  _private_
- `double skipChance`  
  _private_
- `WeightedMaterialAsset[] weighedMapEntries`  
  _private_
- `double weight`  
  _private_
- `WeightedMap<MaterialProvider<Material>> weightMap`

#### Methods / Constructors

- **ctor** `build()`
- **method** `MaterialProvider<Material> build(@Nonnull MaterialProviderAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `for(WeightedMaterialAsset entry : this.weighedMapEntries)`
- **ctor** `for(WeightedMaterialAsset weightedMaterialAsset : this.weighedMapEntries)`
- **method** `String getId()`  
  _public_
- **ctor** `noMaterialProvider()`
- **method** `new WeightedMap()`

### class `WeightedMaterialAsset`

```java
static class WeightedMaterialAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, WeightedMaterialAsset>> /* */
```

#### Fields

- `WeightedMaterialAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `MaterialProviderAsset materialProviderAsset`  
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


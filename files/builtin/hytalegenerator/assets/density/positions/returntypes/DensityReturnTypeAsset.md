# builtin/hytalegenerator/assets/density/positions/returntypes/DensityReturnTypeAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/positions/returntypes/DensityReturnTypeAsset.java`

## Types

### class `DensityReturnTypeAsset`

```java
public class DensityReturnTypeAsset extends ReturnTypeAsset /* */
```

#### Fields

- `Density choiceDensity`
- `DensityAsset choiceDensityAsset`  
  _private_
- `BuilderCodec<DensityReturnTypeAsset> CODEC`  
  _final_
- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `double defaultValue`  
  _private_
- `DelimiterAsset[] delimiterAssets`  
  _private_
- `Density> delimiterMap`
- `DensityAsset.Argument densityArgument`
- `DensityAsset densityAsset`  
  _private_
- `double from`  
  _private_
- `String id`  
  _private_
- `MultiCacheDensity multiCacheDensity`
- `double to`  
  _private_

#### Methods / Constructors

- **ctor** `Argument(parentSeed, referenceBundle, workerIndexer)`
- **ctor** `build()`
- **method** `ReturnType build(@Nonnull SeedBox parentSeed, @Nonnull ReferenceBundle referenceBundle, @Nonnull WorkerIndexer workerIndexer)`  
  _public_
- **ctor** `build(densityArgument)`
- **ctor** `build()`
- **method** `new ConstantDensityAsset()`
- **method** `new ConstantDensityAsset()`
- **ctor** `for(DelimiterAsset delimiter : this.delimiterAssets)`
- **method** `String getId()`  
  _public_

### class `DelimiterAsset`

```java
static class DelimiterAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, FieldFunctionMaterialProviderAsset.DelimiterAsset>> /* */
```

#### Fields

- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `DensityAsset densityAsset`  
  _private_
- `double from`  
  _private_
- `String id`  
  _private_
- `double to`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new ConstantDensityAsset()`
- **method** `String getId()`  
  _public_


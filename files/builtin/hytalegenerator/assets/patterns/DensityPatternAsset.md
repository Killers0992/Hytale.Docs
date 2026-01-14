# builtin/hytalegenerator/assets/patterns/DensityPatternAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/patterns/DensityPatternAsset.java`

## Types

### class `DensityPatternAsset`

```java
public class DensityPatternAsset extends PatternAsset /* */
```

#### Fields

- `BuilderCodec<DensityPatternAsset> CODEC`  
  _final_
- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `DelimiterAsset[] delimiterAssets`  
  _private_
- `DensityAsset densityAsset`  
  _private_
- `Density field`
- `String id`  
  _private_
- `double max`  
  _private_
- `double min`  
  _private_
- `FieldFunctionPattern out`

#### Methods / Constructors

- **ctor** `addDelimiter(asset.min, asset.max)`
- **ctor** `build()`
- **method** `Pattern build(@Nonnull PatternAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantDensityAsset()`
- **method** `new FieldFunctionPattern(field)`
- **ctor** `for(DelimiterAsset asset : this.delimiterAssets)`
- **method** `String getId()`  
  _public_
- **ctor** `noPattern()`

### class `DelimiterAsset`

```java
static class DelimiterAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, DelimiterAsset>> /* */
```

#### Fields

- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `double max`  
  _private_
- `double min`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `String getId()`  
  _public_


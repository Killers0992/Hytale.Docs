# builtin/hytalegenerator/assets/tintproviders/DensityDelimitedTintProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/tintproviders/DensityDelimitedTintProviderAsset.java`

## Types

### class `DensityDelimitedTintProviderAsset`

```java
public class DensityDelimitedTintProviderAsset extends TintProviderAsset /* */
```

#### Fields

- `BuilderCodec<DensityDelimitedTintProviderAsset> CODEC`  
  _final_
- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `DelimiterAsset[] delimiterAssets`  
  _private_
- `List<DelimiterDouble<TintProvider>> delimiters`
- `Density density`
- `DensityAsset densityAsset`  
  _private_
- `TintProvider environmentProvider`
- `String id`  
  _private_
- `RangeDouble range`
- `RangeDoubleAsset rangeAsset`  
  _private_
- `TintProviderAsset tintProviderAsset`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `TintProvider build(@Nonnull TintProviderAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **method** `DelimiterDouble<TintProvider> build(@Nonnull TintProviderAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **ctor** `build(argument)`
- **method** `new DelimiterDouble(range, environmentProvider)`
- **method** `new DensityDelimitedTintProvider(delimiters, density)`
- **ctor** `for(DelimiterAsset delimiterAsset : this.delimiterAssets)`
- **ctor** `getFallbackAsset()`
- **ctor** `getFallbackAsset()`
- **method** `String getId()`  
  _public_
- **ctor** `noTintProvider()`
- **method** `new RangeDoubleAsset()`

### class `DelimiterAsset`

```java
static class DelimiterAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, DelimiterAsset>> /* */
```

#### Fields

- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `TintProvider environmentProvider`
- `String id`  
  _private_
- `RangeDouble range`
- `RangeDoubleAsset rangeAsset`  
  _private_
- `TintProviderAsset tintProviderAsset`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `DelimiterDouble<TintProvider> build(@Nonnull TintProviderAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **ctor** `build(argument)`
- **method** `new DelimiterDouble(range, environmentProvider)`
- **ctor** `getFallbackAsset()`
- **method** `String getId()`  
  _public_
- **method** `new RangeDoubleAsset()`


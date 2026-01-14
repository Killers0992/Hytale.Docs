# builtin/hytalegenerator/assets/environmentproviders/DensityDelimitedEnvironmentProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/environmentproviders/DensityDelimitedEnvironmentProviderAsset.java`

## Types

### class `DensityDelimitedEnvironmentProviderAsset`

```java
public class DensityDelimitedEnvironmentProviderAsset extends EnvironmentProviderAsset /* */
```

#### Fields

- `BuilderCodec<DensityDelimitedEnvironmentProviderAsset> CODEC`  
  _final_
- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `DelimiterAsset[] delimiterAssets`  
  _private_
- `List<DelimiterDouble<EnvironmentProvider>> delimiters`
- `Density density`
- `DensityAsset densityAsset`  
  _private_
- `EnvironmentProvider environmentProvider`
- `EnvironmentProviderAsset environmentProviderAsset`  
  _private_
- `String id`  
  _private_
- `RangeDouble range`
- `RangeDoubleAsset rangeAsset`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `EnvironmentProvider build(@Nonnull EnvironmentProviderAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **method** `DelimiterDouble<EnvironmentProvider> build(@Nonnull EnvironmentProviderAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **ctor** `build(argument)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **method** `new DelimiterDouble(range, environmentProvider)`
- **method** `new DensityDelimitedEnvironmentProvider(delimiters, density)`
- **ctor** `for(DelimiterAsset delimiterAsset : this.delimiterAssets)`
- **ctor** `getFallbackAsset()`
- **ctor** `getFallbackAsset()`
- **method** `String getId()`  
  _public_
- **ctor** `noEnvironmentProvider()`
- **method** `new RangeDoubleAsset()`

### class `DelimiterAsset`

```java
static class DelimiterAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, DelimiterAsset>> /* */
```

#### Fields

- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `EnvironmentProvider environmentProvider`
- `EnvironmentProviderAsset environmentProviderAsset`  
  _private_
- `String id`  
  _private_
- `RangeDouble range`
- `RangeDoubleAsset rangeAsset`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `DelimiterDouble<EnvironmentProvider> build(@Nonnull EnvironmentProviderAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **ctor** `build(argument)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new DelimiterDouble(range, environmentProvider)`
- **ctor** `getFallbackAsset()`
- **method** `String getId()`  
  _public_
- **method** `new RangeDoubleAsset()`


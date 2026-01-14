# builtin/hytalegenerator/assets/positionproviders/FieldFunctionPositionProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/positionproviders/FieldFunctionPositionProviderAsset.java`

## Types

### class `FieldFunctionPositionProviderAsset`

```java
public class FieldFunctionPositionProviderAsset extends PositionProviderAsset
```

#### Fields

- `BuilderCodec<FieldFunctionPositionProviderAsset> CODEC`  
  _final_
- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `DelimiterAsset[] delimiterAssets`  
  _private_
- `DensityAsset densityAsset`  
  _private_
- `DelimiterAsset[] EMPTY_DELIMITER_ASSETS`  
  _final_
- `Density functionTree`
- `String id`  
  _private_
- `double max`  
  _private_
- `double min`  
  _private_
- `FieldFunctionPositionProvider out`
- `PositionProvider positionProvider`
- `PositionProviderAsset positionProviderAsset`  
  _private_

#### Methods / Constructors

- **ctor** `addDelimiter(asset.min, asset.max)`
- **ctor** `build()`
- **method** `PositionProvider build(@Nonnull PositionProviderAsset.Argument argument)`  
  _public_
- **ctor** `build(argument)`
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **method** `new ConstantDensityAsset()`
- **method** `new FieldFunctionPositionProvider(functionTree, positionProvider)`
- **ctor** `for(DelimiterAsset asset : this.delimiterAssets)`
- **method** `String getId()`  
  _public_
- **method** `new ListPositionProviderAsset()`
- **ctor** `noPositionProvider()`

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


# builtin/hytalegenerator/assets/materialproviders/StripedMaterialProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/StripedMaterialProviderAsset.java`

## Types

### class `StripedMaterialProviderAsset`

```java
public class StripedMaterialProviderAsset extends MaterialProviderAsset /* */
```

#### Fields

- `int bottomY`  
  _private_
- `BuilderCodec<StripedMaterialProviderAsset> CODEC`  
  _final_
- `StripeAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `MaterialProvider<Material> materialProvider`
- `MaterialProviderAsset materialProviderAsset`  
  _private_
- `StripedMaterialProvider.Stripe stripe`
- `StripeAsset[] stripeAssets`  
  _private_
- `ArrayList<StripedMaterialProvider.Stripe> stripes`
- `int topY`  
  _private_

#### Methods / Constructors

- **ctor** `add(stripe)`
- **ctor** `build()`
- **method** `MaterialProvider<Material> build(@Nonnull MaterialProviderAsset.Argument argument)`  
  _public_
- **ctor** `build(argument)`
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantMaterialProviderAsset()`
- **ctor** `for(StripeAsset asset : this.stripeAssets)`
- **method** `String getId()`  
  _public_
- **ctor** `if(asset == null)`
- **ctor** `noMaterialProvider()`
- **ctor** `Stripe(asset.topY, asset.bottomY)`
- **method** `new StripedMaterialProvider(materialProvider, stripes)`
- **ctor** `warning("Couldn't load a strip asset, will skip it.")`

### class `StripeAsset`

```java
static class StripeAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, StripeAsset>> /* */
```

#### Fields

- `int bottomY`  
  _private_
- `StripeAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `int topY`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `String getId()`  
  _public_


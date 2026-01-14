# server/core/asset/type/responsecurve/config/ResponseCurve.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/responsecurve/config/ResponseCurve.java`

## Types

### class `ResponseCurve`

```java
abstract class ResponseCurve implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, ResponseCurve>>
```

#### Fields

- `ResponseCurve>> ASSET_STORE`
- `return ASSET_STORE`
- `BuilderCodec<ResponseCurve> BASE_CODEC`  
  _final_
- `ResponseCurve> CODEC`
- `AssetExtraInfo.Data extraData`  
  _protected_
- `String id`  
  _protected_
- `int index`  
  _private_
- `WeakReference<ResponseCurve> reference`  
  _protected_
- `WeakReference<ResponseCurve> reference`  
  _private_
- `ResponseCurve responseCurve`
- `return responseCurve`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `double computeY(double paramDouble)`  
  _abstract_
- **method** `ResponseCurve get()`  
  _public_
- **ctor** `get()`
- **ctor** `getAsset(this.index)`
- **method** `ResponseCurve> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ResponseCurve>> getAssetStore()`
- **ctor** `getAssetStore(ResponseCurve.class)`
- **method** `String getId()`  
  _public_
- **method** `WeakReference<ResponseCurve> getReference()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `if(responseCurve == null)`
- **method** `public Reference(int index, @Nonnull ResponseCurve responseCurve)`
- **ctor** `register("Exponential", ExponentialResponseCurve.class, ExponentialResponseCurve.CODEC)`
- **ctor** `register("Logistic", LogisticResponseCurve.class, LogisticResponseCurve.CODEC)`
- **ctor** `register("SineWave", SineWaveResponseCurve.class, SineWaveResponseCurve.CODEC)`
- **method** `public ResponseCurve(String id)`
- **method** `protected ResponseCurve()`
- **method** `String toString()`  
  _public_

### class `Reference`

```java
static class Reference
```

#### Fields

- `int index`  
  _private_
- `WeakReference<ResponseCurve> reference`  
  _private_
- `ResponseCurve responseCurve`
- `return responseCurve`

#### Methods / Constructors

- **method** `ResponseCurve get()`  
  _public_
- **ctor** `get()`
- **ctor** `getAsset(this.index)`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `if(responseCurve == null)`
- **method** `public Reference(int index, @Nonnull ResponseCurve responseCurve)`


# assetstore/MissingAssetException.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/MissingAssetException.java`

## Types

### class `MissingAssetException`

```java
public class MissingAssetException extends RuntimeException /* */
```

#### Fields

- `Object assetId`  
  _private_
- `JsonAsset> assetType`
- `String field`  
  _private_
- `ValidationResults validationResults`
- `ValidationResults validationResults`

#### Methods / Constructors

- **method** `Object getAssetId()`  
  _public_
- **method** `JsonAsset> getAssetType()`
- **method** `String getField()`  
  _public_
- **ctor** `getValidationResults()`
- **ctor** `getValidationResults()`
- **method** `void handle(@Nonnull ExtraInfo extraInfo, String field, @Nonnull Class<? extends JsonAsset> assetType, Object assetId)`  
  _static_
- **method** `void handle(@Nonnull ExtraInfo extraInfo, String field, @Nonnull Class<? extends JsonAsset> assetType, Object assetId, String extra)`  
  _static_
- **ctor** `handleMissingAsset(field, assetType, assetId)`
- **ctor** `handleMissingAsset(field, assetType, assetId, extra)`
- **ctor** `if(validationResults instanceof AssetValidationResults)`
- **ctor** `if(validationResults instanceof AssetValidationResults)`
- **method** `public MissingAssetException(String field, @Nonnull Class<? extends JsonAsset> assetType, Object assetId)`
- **method** `public MissingAssetException(String field, @Nonnull Class<? extends JsonAsset> assetType, Object assetId, String extra)`
- **method** `new MissingAssetException(field, assetType, assetId)`
- **method** `new MissingAssetException(field, assetType, assetId, extra)`


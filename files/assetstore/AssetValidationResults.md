# assetstore/AssetValidationResults.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/AssetValidationResults.java`

## Types

### class `AssetValidationResults`

```java
public class AssetValidationResults extends ValidationResults
```

#### Fields

- `AssetExtraInfo<?> assetExtraInfo`
- `JsonAsset>> disabledMissingAssetClasses`
- `ExtraInfo extraInfo`
- `String file`

#### Methods / Constructors

- **ctor** `add(assetType)`
- **method** `public AssetValidationResults(ExtraInfo extraInfo)`
- **method** `void disableMissingAssetFor(Class<? extends JsonAsset> assetType)`  
  _public_
- **ctor** `for(ValidationResults.ValidatorResultsHolder holder : this.validatorExceptions)`
- **ctor** `getAssetPath()`
- **method** `void handleMissingAsset(String field, @Nonnull Class<? extends JsonAsset> assetType, Object assetId)`  
  _public_
- **method** `void handleMissingAsset(String field, @Nonnull Class<? extends JsonAsset> assetType, Object assetId, String extra)`  
  _public_
- **ctor** `if(path == null)`
- **ctor** `if(extraInfo instanceof AssetExtraInfo)`
- **method** `void logOrThrowValidatorExceptions(@NonNullDecl HytaleLogger logger, @NonNullDecl String msg)`  
  _public_
- **method** `void logOrThrowValidatorExceptions(@NonNullDecl HytaleLogger logger, @NonNullDecl String msg, @Nullable Path path, int lineOffset)`  
  _public_
- **ctor** `logOrThrowValidatorExceptions(logger, msg)`
- **method** `new MatchException(null, null)`
- **method** `new MissingAssetException(field, assetType, assetId)`
- **method** `new MissingAssetException(field, assetType, assetId, extra)`
- **ctor** `super(extraInfo)`
- **ctor** `toString()`


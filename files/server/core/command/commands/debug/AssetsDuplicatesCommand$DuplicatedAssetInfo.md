# server/core/command/commands/debug/AssetsDuplicatesCommand$DuplicatedAssetInfo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/AssetsDuplicatesCommand$DuplicatedAssetInfo.java`

## Types

### class `DuplicatedAssetInfo`

```java
public class DuplicatedAssetInfo
```

#### Fields

- `List<CommonAssetRegistry.PackAsset> assets`  
  _final_
- `CommonAsset commonAsset`
- `Comparator<DuplicatedAssetInfo> COMPARATOR`  
  _final_
- `Comparator<DuplicatedAssetInfo> COMPARATOR_REVERSE`  
  _final_
- `FileCommonAsset fileCommonAsset`
- `String hash`  
  _final_
- `Path path`
- `long wastedSpace`

#### Methods / Constructors

- **ctor** `asset()`
- **method** `CompletableFuture<Void> calculateTotalSize()`  
  _public_
- **ctor** `comparingLong(o -> o.wastedSpace)`
- **method** `public DuplicatedAssetInfo(@Nonnull String hash, @Nonnull List<CommonAssetRegistry.PackAsset> assets)`
- **ctor** `getFile()`
- **ctor** `if(commonAsset instanceof FileCommonAsset)`
- **ctor** `reverseOrder(COMPARATOR)`


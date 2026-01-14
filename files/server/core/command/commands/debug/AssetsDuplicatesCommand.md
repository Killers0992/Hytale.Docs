# server/core/command/commands/debug/AssetsDuplicatesCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/AssetsDuplicatesCommand.java`

## Types

### class `AssetsDuplicatesCommand`

```java
public class AssetsDuplicatesCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `List<CommonAssetRegistry.PackAsset> assets`  
  _final_
- `CommonAsset commonAsset`
- `Comparator<DuplicatedAssetInfo> COMPARATOR`  
  _final_
- `Comparator<DuplicatedAssetInfo> COMPARATOR_REVERSE`  
  _final_
- `Set<Message> duplicateAssets`
- `DuplicatedAssetInfo duplicateInfo`
- `FileCommonAsset fileCommonAsset`
- `String hash`  
  _final_
- `Message header`
- `ObjectArrayList<CompletableFuture<Void>> objectArrayList`
- `ObjectArrayList<DuplicatedAssetInfo> objectArrayList1`
- `Path path`
- `boolean reverse`
- `FlagArg reverseFlag`  
  _final_
- `long totalWastedSpace`
- `long wastedSpace`

#### Methods / Constructors

- **ctor** `add(duplicateInfo)`
- **ctor** `asset()`
- **method** `public AssetsDuplicatesCommand()`
- **ctor** `booleanValue()`
- **method** `CompletableFuture<Void> calculateTotalSize()`  
  _public_
- **ctor** `comparingLong(o -> o.wastedSpace)`
- **method** `public DuplicatedAssetInfo(@Nonnull String hash, @Nonnull List<CommonAssetRegistry.PackAsset> assets)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(DuplicatedAssetInfo duplicateInfo : duplicates)`
- **ctor** `getFile()`
- **ctor** `if(commonAsset instanceof FileCommonAsset)`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `reverseOrder(COMPARATOR)`
- **ctor** `super("duplicates", "server.commands.assets.duplicates.desc")`
- **ctor** `thenAccept(aVoid -> { /* */ duplicates.sort(reverse ? DuplicatedAssetInfo.COMPARATOR_REVERSE : DuplicatedAssetInfo.COMPARATOR)`
- **ctor** `withFlagArg("reverse", "server.commands.assets.duplicates.reverse.desc")`

### class `DuplicatedAssetInfo`

```java
static class DuplicatedAssetInfo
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


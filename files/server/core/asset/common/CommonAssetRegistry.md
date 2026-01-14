# server/core/asset/common/CommonAssetRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/common/CommonAssetRegistry.java`

## Types

### class `CommonAssetRegistry`

```java
public class CommonAssetRegistry
```

#### Fields

- `CommonAssetRegistry.PackAsset activeAsset`  
  _private_
- `boolean added`
- `boolean addHash`
- `List<PackAsset> asset`
- `CommonAsset asset`  
  _final_
- `List<PackAsset>> assetByHashMap`
- `List<PackAsset>> assetByNameMap`
- `List<PackAsset> assets`
- `List<PackAsset> commonAssets`
- `List<PackAsset> commonAssets`
- `AtomicInteger duplicateAssetCount`  
  _final_
- `int duplicateAssetId`  
  _private_
- `PackAsset e`
- `PackAsset e`
- `return false`
- `return false`
- `return false`
- `int i`
- `List<PackAsset> list`
- `PackAsset newCurrent`
- `CommonAssetRegistry.PackAsset newPackAsset`  
  _private_
- `return null`
- `return null`
- `ObjectArrayList> object2ObjectOpenHashMap`
- `ObjectArrayList<CommonAsset> objectArrayList`
- `List<PackAsset> oldAssets`
- `String pack`  
  _final_
- `PackAsset packAsset`
- `List<PackAsset> packAssets`
- `PackAsset previousCurrent`
- `CommonAssetRegistry.PackAsset[] previousHashAssets`  
  _private_
- `CommonAssetRegistry.PackAsset previousNameAsset`  
  _private_
- `AddCommonAssetResult result`
- `return result`
- `return true`
- `return true`
- `Collection<List<PackAsset>> unmodifiableAssetByNameMapValues`  
  _final_
- `return unmodifiableAssetByNameMapValues`

#### Methods / Constructors

- **ctor** `add(result.newPackAsset)`
- **ctor** `add(result.newPackAsset)`
- **ctor** `add(newCurrent)`
- **method** `AddCommonAssetResult addCommonAsset(String pack, @Nonnull CommonAsset asset)`  
  _static_
- **method** `new AddCommonAssetResult()`
- **ctor** `asset()`
- **method** `CommonAsset asset()`  
  _public_
- **method** `new AtomicInteger()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void clearAllAssets()`  
  _static_
- **ctor** `containsKey(name)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(packAsset.asset)`
- **ctor** `for(int i = 0; i < list.size()`
- **ctor** `for(PackAsset asset : assets)`
- **ctor** `for(PackAsset packAsset : packAssets)`
- **ctor** `get()`
- **ctor** `get(i)`
- **ctor** `get(name)`
- **ctor** `get(name)`
- **ctor** `get(name)`
- **method** `CommonAssetRegistry.PackAsset getActiveAsset()`  
  _public_
- **method** `Collection<List<PackAsset>> getAllAssets()`  
  _static_
- **ctor** `getAndIncrement()`
- **method** `CommonAsset getByHash(@Nonnull String hash)`  
  _static_
- **method** `CommonAsset getByName(String name)`  
  _static_
- **method** `List<CommonAsset> getCommonAssetsStartingWith(String pack, String name)`  
  _static_
- **method** `int getDuplicateAssetCount()`  
  _static_
- **method** `int getDuplicateAssetId()`  
  _public_
- **method** `List<PackAsset>> getDuplicatedAssets()`
- **ctor** `getLast()`
- **ctor** `getLast()`
- **ctor** `getLast()`
- **ctor** `getLast()`
- **method** `CommonAssetRegistry.PackAsset getNewPackAsset()`  
  _public_
- **method** `CommonAssetRegistry.PackAsset[] getPreviousHashAssets()`  
  _public_
- **method** `CommonAssetRegistry.PackAsset getPreviousNameAsset()`  
  _public_
- **method** `boolean hasCommonAsset(String name)`  
  _static_
- **method** `boolean hasCommonAsset(AssetPack pack, String name)`  
  _static_
- **method** `int hashCode()`  
  _final_
- **ctor** `if(!added)`
- **ctor** `if(addHash)`
- **ctor** `if(result.previousHashAssets != null || result.previousNameAsset != null)`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **ctor** `of(false, previousCurrent)`
- **ctor** `of(true, newCurrent)`
- **method** `String pack()`  
  _public_
- **method** `new PackAsset(pack, asset)`
- **method** `public PackAsset(String pack, CommonAsset asset)`
- **ctor** `remove(e)`
- **ctor** `remove(e)`
- **ctor** `removeCommonAssetByHash0(previousCurrent)`
- **ctor** `removeCommonAssetByHash0(previousCurrent)`
- **method** `void removeCommonAssetByHash0(@Nonnull PackAsset oldAsset)`  
  _static_
- **method** `BooleanObjectPair<PackAsset> removeCommonAssetByName(String pack, String name)`  
  _static_
- **ctor** `replaceBackslashWithForwardSlash(name)`
- **ctor** `replaceBackslashWithForwardSlash(name)`
- **ctor** `set(i, result.newPackAsset)`
- **ctor** `toArray(x$0 -> new PackAsset[x$0])`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `AddCommonAssetResult`

```java
static class AddCommonAssetResult
```

#### Fields

- `CommonAssetRegistry.PackAsset activeAsset`  
  _private_
- `int duplicateAssetId`  
  _private_
- `CommonAssetRegistry.PackAsset newPackAsset`  
  _private_
- `CommonAssetRegistry.PackAsset[] previousHashAssets`  
  _private_
- `CommonAssetRegistry.PackAsset previousNameAsset`  
  _private_

#### Methods / Constructors

- **method** `CommonAssetRegistry.PackAsset getActiveAsset()`  
  _public_
- **method** `int getDuplicateAssetId()`  
  _public_
- **method** `CommonAssetRegistry.PackAsset getNewPackAsset()`  
  _public_
- **method** `CommonAssetRegistry.PackAsset[] getPreviousHashAssets()`  
  _public_
- **method** `CommonAssetRegistry.PackAsset getPreviousNameAsset()`  
  _public_
- **method** `String toString()`  
  _public_

### class `PackAsset`

```java
final class PackAsset extends Record
```

#### Fields

- `CommonAsset asset`  
  _final_
- `return false`
- `return false`
- `String pack`  
  _final_
- `PackAsset packAsset`
- `return true`

#### Methods / Constructors

- **method** `CommonAsset asset()`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(packAsset.asset)`
- **method** `int hashCode()`  
  _final_
- **method** `String pack()`  
  _public_
- **method** `public PackAsset(String pack, CommonAsset asset)`
- **method** `String toString()`  
  _public_


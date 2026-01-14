# builtin/asseteditor/datasource/StandardDataSource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/datasource/StandardDataSource.java`

## Types

### class `StandardDataSource`

```java
public class StandardDataSource implements DataSource
```

### class `EditorFileSaveInfo`

```java
final class EditorFileSaveInfo extends Record
```

#### Fields

- `BsonArray assets`
- `BsonArray assetsArray`
- `byte[] bytes`
- `BsonDocument doc`
- `BsonDocument doc`
- `long expiryMs`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `Deque<EditorFileSaveInfo> fileSaveInfos`
- `Deque<EditorFileSaveInfo> fileSaves`
- `String hash`  
  _final_
- `String hash`
- `String hash`
- `String hash`
- `ModifiedAsset modifiedAsset`
- `ModifiedAsset modifiedAsset`
- `ModifiedAsset modifiedAsset`
- `ModifiedAsset modifiedAsset`
- `ModifiedAsset modifiedAsset`
- `long now`
- `return null`
- `return null`
- `ModifiedAsset oldestAsset`
- `Path path`
- `Path path`
- `Path path`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `new AssetTree(rootPath, packKey, isImmutable, this.isAssetPackBeDeleteable)`
- **method** `new AssetTree(this.rootPath, this.packKey, this.isImmutable, this.isAssetPackBeDeleteable, assetTypes)`
- **method** `new BsonArray()`
- **method** `new BsonDocument()`
- **method** `boolean canAssetPackBeDeleted()`  
  _public_
- **ctor** `cancel(false)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception ex)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **method** `boolean createAsset(Path assetPath, byte[] bytes, EditorClient editorClient)`  
  _public_
- **method** `boolean createDirectory(Path dirPath, EditorClient editorClient)`  
  _public_
- **ctor** `currentTimeMillis()`
- **method** `boolean deleteAsset(Path assetPath, EditorClient editorClient)`  
  _public_
- **method** `boolean deleteDirectory(Path dirPath)`  
  _public_
- **method** `boolean doesAssetExist(Path assetPath)`  
  _public_
- **method** `boolean doesDirectoryExist(Path folderPath)`  
  _public_
- **ctor** `EditorFileSaveInfo(String hash, long expiryMs)`
- **method** `boolean equals(Object o)`  
  _final_
- **method** `long expiryMs()`  
  _public_
- **ctor** `for(BsonValue asset : assets)`
- **ctor** `for(EditorFileSaveInfo m : fileSaveInfos)`
- **ctor** `get(assetPath)`
- **ctor** `getArray("Assets")`
- **method** `byte[] getAssetBytes(Path assetPath)`  
  _public_
- **ctor** `getAssetBytes(assetPath)`
- **method** `AssetTree getAssetTree()`  
  _public_
- **method** `Path getFullPathToAssetData(Path assetPath)`  
  _public_
- **method** `Instant getLastModificationTimestamp(Path assetPath)`  
  _public_
- **method** `PluginManifest getManifest()`  
  _public_
- **method** `ModifiedAsset> getRecentlyModifiedAssets()`
- **method** `Path getRootPath()`  
  _public_
- **method** `String hash()`  
  _public_
- **method** `int hashCode()`  
  _final_
- **ctor** `if(modifiedAsset == null)`
- **ctor** `if(bytes == null)`
- **ctor** `if(oldestAsset == null)`
- **method** `boolean isImmutable()`  
  _public_
- **method** `boolean isInModsDirectory(Path path)`  
  _static_
- **ctor** `join()`
- **method** `AssetTree loadAssetTree(Collection<AssetTypeHandler> assetTypes)`  
  _public_
- **ctor** `loadRecentModifications()`
- **method** `void loadRecentModifications()`  
  _private_
- **ctor** `log("Failed to save assets index")`
- **ctor** `log("Saving recent asset modification index...")`
- **ctor** `log("Failed to save recent asset modification index...")`
- **ctor** `log("Failed to create directory %s", dirPath)`
- **ctor** `log("Failed to delete directory %s", dirPath)`
- **ctor** `log("Failed to move directory %s to %s", oldDirPath, newDirPath)`
- **ctor** `log("Failed to read asset %s", assetPath)`
- **ctor** `log("Failed to update asset %s", assetPath)`
- **ctor** `log("Failed to create asset %s", assetPath)`
- **ctor** `log("Failed to delete asset %s", assetPath)`
- **ctor** `log("Failed to move asset %s to %s", oldAssetPath, newAssetPath)`
- **ctor** `markEditedBy(editorClient)`
- **ctor** `markEditedBy(editorClient)`
- **ctor** `markEditedBy(editorClient)`
- **ctor** `markEditedBy(editorClient)`
- **method** `new ModifiedAsset()`
- **method** `new ModifiedAsset()`
- **method** `new ModifiedAsset()`
- **method** `new ModifiedAsset()`
- **method** `boolean moveAsset(Path oldAssetPath, Path newAssetPath, EditorClient editorClient)`  
  _public_
- **method** `boolean moveDirectory(Path oldDirPath, Path newDirPath)`  
  _public_
- **ctor** `put(modifiedAsset.path, modifiedAsset)`
- **ctor** `put(modifiedAsset.path, modifiedAsset)`
- **ctor** `putModifiedAsset(modifiedAsset)`
- **ctor** `putModifiedAsset(modifiedAsset)`
- **ctor** `putModifiedAsset(modifiedAsset)`
- **ctor** `putModifiedAsset(modifiedAsset)`
- **method** `void putModifiedAsset(ModifiedAsset modifiedAsset)`  
  _public_
- **ctor** `remove(oldestAsset.path)`
- **ctor** `removeFirst()`
- **method** `Path resolveAbsolutePath(Path path)`  
  _public_
- **method** `return resolveAbsolutePath(assetPath)`
- **ctor** `resolveAbsolutePath(assetPath)`
- **ctor** `resolveAbsolutePath(assetPath)`
- **ctor** `saveRecentModifications()`
- **ctor** `saveRecentModifications()`
- **method** `void saveRecentModifications()`  
  _public_
- **ctor** `set(true)`
- **ctor** `set(true)`
- **ctor** `sha256(bytes)`
- **ctor** `sha256(bytes)`
- **ctor** `sha256(bytes)`
- **method** `boolean shouldReloadAssetFromDisk(Path assetPath)`  
  _public_
- **method** `void shutdown()`  
  _public_
- **method** `public StandardDataSource(String packKey, Path rootPath, boolean isImmutable, PluginManifest manifest)`
- **method** `void start()`  
  _public_
- **ctor** `synchronized(fileSaveInfos)`
- **ctor** `synchronized(fileSaves)`
- **ctor** `toAbsolutePath()`
- **method** `String toString()`  
  _final_
- **ctor** `trackEditorFileSave(assetPath, hash)`
- **ctor** `trackEditorFileSave(assetPath, hash)`
- **method** `void trackEditorFileSave(Path path, String hash)`  
  _private_
- **method** `boolean updateAsset(Path assetPath, byte[] bytes, EditorClient editorClient)`  
  _public_
- **ctor** `write(path, bytes, new OpenOption[] { StandardOpenOption.WRITE, StandardOpenOption.TRUNCATE_EXISTING, StandardOpenOption.WRITE })`
- **ctor** `write(path, bytes, new OpenOption[] { StandardOpenOption.CREATE })`
- **ctor** `writeDocument(this.recentModificationsFilePath, doc)`


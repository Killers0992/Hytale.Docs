# builtin/asseteditor/datasource/DataSource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/datasource/DataSource.java`
- **Package:** `com.hypixel.hytale.builtin.asseteditor.datasource`

## Imports

- `com.hypixel.hytale.builtin.asseteditor.AssetTree`
- `com.hypixel.hytale.builtin.asseteditor.assettypehandler.AssetTypeHandler`
- `com.hypixel.hytale.builtin.asseteditor.EditorClient`
- `com.hypixel.hytale.common.plugin.PluginManifest`
- `java.nio.file.Path`
- `java.time.Instant`
- `java.util.Collection`

## Types

### interface `DataSource`

```java
public interface DataSource
```

#### Methods / Constructors

- **method** `boolean createAsset(Path paramPath, byte[] paramArrayOfbyte, EditorClient paramEditorClient)`
- **method** `boolean createDirectory(Path paramPath, EditorClient paramEditorClient)`
- **method** `boolean deleteAsset(Path paramPath, EditorClient paramEditorClient)`
- **method** `boolean deleteDirectory(Path paramPath)`
- **method** `boolean doesAssetExist(Path paramPath)`
- **method** `boolean doesDirectoryExist(Path paramPath)`
- **method** `byte[] getAssetBytes(Path paramPath)`
- **method** `AssetTree getAssetTree()`
- **method** `Path getFullPathToAssetData(Path paramPath)`
- **method** `Instant getLastModificationTimestamp(Path paramPath)`
- **method** `PluginManifest getManifest()`
- **method** `Path getRootPath()`
- **method** `boolean isImmutable()`
- **method** `AssetTree loadAssetTree(Collection<AssetTypeHandler> paramCollection)`
- **method** `boolean moveAsset(Path paramPath1, Path paramPath2, EditorClient paramEditorClient)`
- **method** `boolean moveDirectory(Path paramPath1, Path paramPath2)`
- **method** `boolean shouldReloadAssetFromDisk(Path paramPath)`
- **method** `void shutdown()`
- **method** `void start()`
- **method** `boolean updateAsset(Path paramPath, byte[] paramArrayOfbyte, EditorClient paramEditorClient)`
- **method** `void updateRuntimeAssets()`  
  _default_


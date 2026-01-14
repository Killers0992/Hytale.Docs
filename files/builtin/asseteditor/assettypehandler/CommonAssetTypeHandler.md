# builtin/asseteditor/assettypehandler/CommonAssetTypeHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/assettypehandler/CommonAssetTypeHandler.java`

## Types

### class `CommonAssetTypeHandler`

```java
public class CommonAssetTypeHandler extends AssetTypeHandler
```

#### Fields

- `Path absolutePath`
- `CommonAssetRegistry.PackAsset asset`
- `byte[] bytes`
- `FileCommonAsset commonAsset`
- `HytaleLogger LOGGER`  
  _final_
- `FileCommonAsset newAsset`
- `CommonAssetRegistry.PackAsset newAsset`
- `CommonAssetRegistry.PackAsset oldAsset`
- `CommonAssetRegistry.PackAsset oldAsset`
- `AssetPack pack`
- `String relativePath`
- `String relativePath`
- `BooleanObjectPair<CommonAssetRegistry.PackAsset> removedCommonAsset`
- `CommonAssetRegistry.AddCommonAssetResult result`
- `CommonAssetRegistry.AddCommonAssetResult result`

#### Methods / Constructors

- **ctor** `catch(IOException e)`
- **method** `public CommonAssetTypeHandler(String id, String icon, String fileExtension, AssetEditorEditorType editorType)`
- **method** `new FileCommonAsset(dataPath, relativePath, data)`
- **method** `new FileCommonAsset(absolutePath, relativePath, bytes)`
- **ctor** `forEnclosingClass()`
- **method** `AssetUpdateQuery getDefaultUpdateQuery()`  
  _public_
- **ctor** `getNewPackAsset()`
- **ctor** `getNewPackAsset()`
- **ctor** `getPreviousNameAsset()`
- **ctor** `getPreviousNameAsset()`
- **ctor** `if(removedCommonAsset != null)`
- **method** `AssetTypeHandler.AssetLoadResult loadAsset(AssetPath path, Path dataPath, byte[] data, AssetUpdateQuery updateQuery, EditorClient editorClient)`  
  _public_
- **ctor** `log("Failed to load file %s", absolutePath)`
- **ctor** `readAllBytes(absolutePath)`
- **method** `AssetTypeHandler.AssetLoadResult restoreOriginalAsset(@Nonnull AssetPath originalAssetPath, AssetUpdateQuery updateQuery)`  
  _public_
- **ctor** `toAbsolutePath()`
- **method** `AssetTypeHandler.AssetLoadResult unloadAsset(@Nonnull AssetPath path, @Nonnull AssetUpdateQuery updateQuery)`  
  _public_


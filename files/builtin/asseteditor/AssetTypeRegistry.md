# builtin/asseteditor/AssetTypeRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/AssetTypeRegistry.java`

## Types

### class `AssetTypeRegistry`

```java
public class AssetTypeRegistry
```

#### Fields

- `AssetTypeHandler assetTypeHandler`
- `return assetTypeHandler`
- `AssetTypeHandler> assetTypeHandlers`
- `String extension`
- `return false`
- `return handler`
- `HytaleLogger LOGGER`  
  _final_
- `return null`
- `return null`
- `return null`
- `ObjectArrayList<AssetEditorAssetType> objectArrayList`
- `AssetEditorSetupAssetTypes setupPacket`  
  _private_
- `return true`

#### Methods / Constructors

- **ctor** `forEnclosingClass()`
- **ctor** `get(id)`
- **method** `AssetTypeHandler getAssetTypeHandler(String id)`  
  _public_
- **method** `AssetTypeHandler getAssetTypeHandlerForPath(@Nonnull Path path)`  
  _public_
- **ctor** `getAssetTypeHandlerForPath(assetPath)`
- **ctor** `getFileExtension(path)`
- **method** `AssetTypeHandler> getRegisteredAssetTypeHandlers()`
- **ctor** `if(assetTypeHandler == null)`
- **ctor** `if(requestToken != -1)`
- **method** `boolean isPathInAssetTypeFolder(@Nonnull Path path)`  
  _public_
- **ctor** `log("Invalid asset type for %s", assetPath)`
- **method** `new ObjectArrayList()`
- **method** `void registerAssetType(@Nonnull AssetTypeHandler assetType)`  
  _public_
- **method** `void sendPacket(@Nonnull EditorClient editorClient)`  
  _public_
- **method** `void setupPacket()`  
  _public_
- **method** `AssetTypeHandler tryGetAssetTypeHandler(@Nonnull Path assetPath, @Nonnull EditorClient editorClient, int requestToken)`  
  _public_
- **method** `void unregisterAssetType(@Nonnull AssetTypeHandler assetType)`  
  _public_


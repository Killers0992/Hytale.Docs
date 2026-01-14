# builtin/asseteditor/assettypehandler/AssetStoreTypeHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/assettypehandler/AssetStoreTypeHandler.java`

## Types

### class `AssetStoreTypeHandler`

```java
public class AssetStoreTypeHandler extends JsonTypeHandler /* */
```

#### Fields

- `AssetStore assetStore`  
  _final_
- `JsonAssetWithMap decodedAsset`
- `Object key`
- `HytaleLogger LOGGER`  
  _final_
- `AssetUpdateQuery.RebuildCacheBuilder rebuildCacheBuilder`
- `Schema schema`

#### Methods / Constructors

- **method** `public AssetStoreTypeHandler(@Nonnull AssetStore assetStore)`
- **ctor** `builder()`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `forEnclosingClass()`
- **method** `AssetStore getAssetStore()`  
  _public_
- **method** `AssetUpdateQuery getDefaultUpdateQuery()`  
  _public_
- **ctor** `getSchema(this.config.id + ".json")`
- **ctor** `if(editorClient != null)`
- **ctor** `if(this.cachedDefaultUpdateQuery == null)`
- **method** `AssetTypeHandler.AssetLoadResult loadAssetFromDocument(AssetPath path, Path dataPath, BsonDocument document, AssetUpdateQuery updateQuery, EditorClient editorClient)`  
  _public_
- **ctor** `log("Failed to load asset", path)`
- **ctor** `log("Failed to restore asset", originalAssetPath)`
- **method** `AssetTypeHandler.AssetLoadResult restoreOriginalAsset(@Nonnull AssetPath originalAssetPath, @Nonnull AssetUpdateQuery updateQuery)`  
  _public_
- **ctor** `setBlockTextures(true)`
- **ctor** `setItemIcons(true)`
- **ctor** `setMapGeometry(true)`
- **ctor** `setModels(true)`
- **ctor** `setModelTextures(true)`
- **ctor** `switch(cache)`
- **method** `AssetTypeHandler.AssetLoadResult unloadAsset(@Nonnull AssetPath path, @Nonnull AssetUpdateQuery updateQuery)`  
  _public_


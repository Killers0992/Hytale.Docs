# builtin/asseteditor/assettypehandler/JsonTypeHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/assettypehandler/JsonTypeHandler.java`

## Types

### class `JsonTypeHandler`

```java
abstract class JsonTypeHandler extends AssetTypeHandler /* */
```

#### Fields

- `char[] buffer`
- `BsonDocument doc`
- `return false`
- `HytaleLogger LOGGER`  
  _final_
- `String str`
- `return true`

#### Methods / Constructors

- **ctor** `catch(Exception exception)`
- **ctor** `catch(Exception exception)`
- **ctor** `forEnclosingClass()`
- **method** `boolean isValidData(@Nonnull byte[] data)`  
  _public_
- **method** `protected JsonTypeHandler(@Nonnull AssetEditorAssetType config)`
- **method** `AssetTypeHandler.AssetLoadResult loadAsset(AssetPath path, Path dataPath, byte[] data, AssetUpdateQuery updateQuery, EditorClient editorClient)`  
  _public_
- **method** `return loadAssetFromDocument(path, dataPath, doc, updateQuery, editorClient)`
- **method** `AssetTypeHandler.AssetLoadResult loadAssetFromDocument(AssetPath paramAssetPath, Path paramPath, BsonDocument paramBsonDocument, AssetUpdateQuery paramAssetUpdateQuery, EditorClient paramEditorClient)`  
  _abstract_
- **method** `AssetTypeHandler.AssetLoadResult loadAssetFromDocument(AssetPath path, Path dataPath, BsonDocument document, EditorClient editorClient)`  
  _public_
- **method** `new String(data, StandardCharsets.UTF_8)`
- **ctor** `super(config)`
- **ctor** `toCharArray()`


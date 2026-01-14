# builtin/asseteditor/event/AssetEditorSelectAssetEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/event/AssetEditorSelectAssetEvent.java`

## Types

### class `AssetEditorSelectAssetEvent`

```java
public class AssetEditorSelectAssetEvent extends EditorClientEvent<Void>
```

#### Fields

- `AssetPath assetFilePath`  
  _final_
- `String assetType`  
  _final_
- `AssetPath previousAssetFilePath`  
  _final_
- `String previousAssetType`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorSelectAssetEvent(EditorClient editorClient, String assetType, AssetPath assetFilePath, String previousAssetType, AssetPath previousAssetFilePath)`
- **method** `AssetPath getAssetFilePath()`  
  _public_
- **method** `String getAssetType()`  
  _public_
- **method** `AssetPath getPreviousAssetFilePath()`  
  _public_
- **method** `String getPreviousAssetType()`  
  _public_
- **ctor** `super(editorClient)`


# builtin/asseteditor/event/AssetEditorAssetCreatedEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/event/AssetEditorAssetCreatedEvent.java`

## Types

### class `AssetEditorAssetCreatedEvent`

```java
public class AssetEditorAssetCreatedEvent extends EditorClientEvent<String>
```

#### Fields

- `Path assetPath`  
  _final_
- `String assetType`  
  _final_
- `String buttonId`  
  _final_
- `byte[] data`  
  _final_

#### Methods / Constructors

- **method** `public AssetEditorAssetCreatedEvent(EditorClient editorClient, String assetType, Path assetPath, byte[] data, String buttonId)`
- **method** `Path getAssetPath()`  
  _public_
- **method** `String getAssetType()`  
  _public_
- **method** `String getButtonId()`  
  _public_
- **method** `byte[] getData()`  
  _public_
- **ctor** `super(editorClient)`


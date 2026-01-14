# builtin/asseteditor/UndoRedoManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/UndoRedoManager.java`

## Types

### class `UndoRedoManager`

```java
public class UndoRedoManager
```

#### Fields

- `AssetUndoRedoInfo> assetUndoRedoInfo`

#### Methods / Constructors

- **method** `AssetUndoRedoInfo clearUndoRedoStack(AssetPath path)`  
  _public_
- **ctor** `get(path)`
- **method** `AssetUndoRedoInfo getOrCreateUndoRedoStack(AssetPath path)`  
  _public_
- **method** `AssetUndoRedoInfo getUndoRedoStack(AssetPath path)`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `put(path, undoRedoInfo)`
- **method** `void putUndoRedoStack(AssetPath path, AssetUndoRedoInfo undoRedoInfo)`  
  _public_
- **ctor** `remove(path)`


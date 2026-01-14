# builtin/asseteditor/event/AssetEditorFetchAutoCompleteDataEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/event/AssetEditorFetchAutoCompleteDataEvent.java`

## Types

### class `AssetEditorFetchAutoCompleteDataEvent`

```java
public class AssetEditorFetchAutoCompleteDataEvent implements IAsyncEvent<String>
```

#### Fields

- `String dataSet`  
  _final_
- `EditorClient editorClient`  
  _final_
- `String query`  
  _final_
- `String[] results`  
  _private_

#### Methods / Constructors

- **method** `public AssetEditorFetchAutoCompleteDataEvent(EditorClient editorClient, String dataSet, String query)`
- **method** `String getDataSet()`  
  _public_
- **method** `EditorClient getEditorClient()`  
  _public_
- **method** `String getQuery()`  
  _public_
- **method** `String[] getResults()`  
  _public_
- **method** `void setResults(String[] results)`  
  _public_
- **method** `String toString()`  
  _public_


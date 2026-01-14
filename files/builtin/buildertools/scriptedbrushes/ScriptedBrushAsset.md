# builtin/buildertools/scriptedbrushes/ScriptedBrushAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/ScriptedBrushAsset.java`

## Types

### class `ScriptedBrushAsset`

```java
public class ScriptedBrushAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, ScriptedBrushAsset>> /* */
```

#### Fields

- `ScriptedBrushAsset> ASSET_MAP`
- `return ASSET_MAP`
- `ScriptedBrushAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String id`  
  _protected_
- `LoadOperationsFromAssetOperation loadOp`
- `List<BrushOperation> operations`  
  _protected_
- `ScriptedBrushAsset targetAsset`

#### Methods / Constructors

- **ctor** `addAll(asset.operations, operations)`
- **ctor** `build()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `for(BrushOperation operation : this.operations)`
- **method** `ScriptedBrushAsset get(@Nonnull String id)`  
  _static_
- **ctor** `getAsset(id)`
- **method** `ScriptedBrushAsset> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `String getId()`  
  _public_
- **method** `List<BrushOperation> getOperations()`  
  _public_
- **ctor** `if(ASSET_MAP == null)`
- **ctor** `if(operation instanceof LoadOperationsFromAssetOperation)`
- **ctor** `if(targetOp instanceof GlobalBrushOperation)`
- **ctor** `if(operation instanceof GlobalBrushOperation)`
- **method** `void loadIntoExecutor(@Nonnull BrushConfigCommandExecutor executor)`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`


# builtin/npceditor/NPCEditorPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npceditor/NPCEditorPlugin.java`

## Types

### class `NPCEditorPlugin`

```java
public class NPCEditorPlugin extends JavaPlugin
```

#### Fields

- `String assetType`
- `AssetEditorPreviewCameraSettings DEFAULT_PREVIEW_CAMERA_SETTINGS`  
  _final_
- `String key`
- `Model model`
- `Model modelPacket`
- `NPCPlugin npcPlugin`
- `Builder<Role> roleBuilder`
- `BuilderInfo roleBuilderInfo`
- `int roleIndex`
- `ISpawnableWithModel spawnable`
- `SpawningContext spawningContext`

#### Methods / Constructors

- **ctor** `forceValidation(roleIndex)`
- **ctor** `get()`
- **ctor** `getAssetType()`
- **ctor** `getIndex(key)`
- **ctor** `getModel()`
- **ctor** `getRoleBuilderInfo(roleIndex)`
- **ctor** `if(roleBuilder instanceof ISpawnableWithModel)`
- **ctor** `if(model == null)`
- **method** `new IllegalArgumentException("Can't find a matching role builder")`
- **method** `new IllegalStateException("Can't find a matching role builder")`
- **method** `public NPCEditorPlugin(@Nonnull JavaPluginInit init)`
- **method** `void onSelectAsset(@Nonnull AssetEditorSelectAssetEvent event)`  
  _static_
- **ctor** `register(AssetEditorSelectAssetEvent.class, NPCEditorPlugin::onSelectAsset)`
- **method** `void setup()`  
  _protected_
- **method** `new SpawningContext()`
- **ctor** `super(init)`
- **ctor** `toPacket()`
- **ctor** `tryGetCachedValidRole(roleIndex)`


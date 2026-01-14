# builtin/buildertools/prefabeditor/commands/PrefabEditSaveAsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/commands/PrefabEditSaveAsCommand.java`

## Types

### class `PrefabEditSaveAsCommand`

```java
public class PrefabEditSaveAsCommand extends AbstractAsyncPlayerCommand
```

#### Fields

- `FlagArg emptyArg`  
  _final_
- `RequiredArg<String> fileNameArg`  
  _final_
- `FlagArg noEntitiesArg`  
  _final_
- `FlagArg noUpdateArg`  
  _final_
- `FlagArg overwriteArg`  
  _final_
- `Player playerComponent`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSessionManager prefabEditSessionManager`
- `DefaultArg<PrefabRootDirectory> prefabPathArg`  
  _final_
- `Path prefabRootPath`
- `Path prefabSavePath`
- `PrefabSaverSettings prefabSaverSettings`
- `PrefabEditingMetadata selectedPrefab`
- `BlockSelection selection`
- `UUID uuid`

#### Methods / Constructors

- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPrefabEditSession(uuid)`
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `getPrefabPath()`
- **ctor** `getSelectedPrefab(uuid)`
- **ctor** `getSelection()`
- **ctor** `getUuid()`
- **ctor** `if(prefabEditSession == null)`
- **ctor** `if(selectedPrefab == null)`
- **method** `public PrefabEditSaveAsCommand()`
- **method** `new PrefabSaverSettings()`
- **ctor** `setBlocks(true)`
- **ctor** `setPrefabPath(prefabSavePath)`
- **ctor** `super("saveas", "server.commands.editprefab.saveAs.desc")`
- **ctor** `withFlagArg("noEntities", "server.commands.editprefab.save.noEntities.desc")`
- **ctor** `withFlagArg("overwrite", "server.commands.editprefab.save.overwrite.desc")`
- **ctor** `withFlagArg("empty", "server.commands.editprefab.save.empty.desc")`
- **ctor** `withFlagArg("noUpdate", "server.commands.editprefab.saveAs.noUpdate.desc")`


# builtin/buildertools/prefabeditor/commands/PrefabEditSaveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/commands/PrefabEditSaveCommand.java`

## Types

### class `PrefabEditSaveCommand`

```java
public class PrefabEditSaveCommand extends AbstractAsyncPlayerCommand
```

#### Fields

- `CompletableFuture[] arrayOfCompletableFuture`
- `boolean confirm`
- `FlagArg confirmArg`  
  _final_
- `FlagArg emptyArg`  
  _final_
- `String fileName`
- `int i`
- `int i1`
- `IntArrayList<Integer> intArrayList`
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION`  
  _final_
- `Message MESSAGE_PATH_OUTSIDE_PREFABS_DIR`  
  _final_
- `FlagArg noEntitiesArg`  
  _final_
- `Path originalPath`
- `Path parent`
- `String parentName`
- `Path path`
- `Path path`
- `Player playerComponent`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSessionManager prefabEditSessionManager`
- `PrefabSaverSettings prefabSaverSettings`
- `PrefabStore prefabStore`
- `int readOnlyCount`
- `Path redirectPath`
- `FlagArg saveAllArg`  
  _final_
- `Path savePath`
- `PrefabEditingMetadata selectedPrefab`
- `BlockSelection selection`
- `PrefabEditingMetadata value`
- `PrefabEditingMetadata[] values`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "all" })`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(PrefabEditingMetadata value : values)`
- **ctor** `for(PrefabEditingMetadata value : values)`
- **ctor** `for(int i = 0; i < values.length; i++)`
- **ctor** `for(int i1 = 0; i1 < prefabSavingFutures.length; i1++)`
- **ctor** `get()`
- **ctor** `getParent()`
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `getPrefabPath()`
- **ctor** `getPrefabPath()`
- **ctor** `getSelection()`
- **ctor** `getWritableSavePath(value, confirm)`
- **ctor** `getWritableSavePath(value, confirm)`
- **ctor** `getWritableSavePath(selectedPrefab, true)`
- **ctor** `getWritableSavePath(selectedPrefab, confirm)`
- **method** `Path getWritableSavePath(@Nonnull PrefabEditingMetadata metadata, boolean confirm)`  
  _static_
- **ctor** `if(prefabEditSession == null)`
- **ctor** `if(readOnlyCount > 0 && !confirm)`
- **ctor** `if(selectedPrefab == null)`
- **method** `boolean isPathInAllowedPrefabDirectory(@Nonnull Path path)`  
  _static_
- **method** `public PrefabEditSaveCommand()`
- **method** `new PrefabSaverSettings()`
- **ctor** `provided(context)`
- **ctor** `resolve(fileName)`
- **ctor** `resolve(fileName)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION)`
- **ctor** `sendMessage(MESSAGE_PATH_OUTSIDE_PREFABS_DIR)`
- **ctor** `sendMessage(MESSAGE_PATH_OUTSIDE_PREFABS_DIR)`
- **ctor** `setBlocks(true)`
- **ctor** `setDirty(false)`
- **ctor** `setDirty(false)`
- **ctor** `setOverwriteExisting(true)`
- **ctor** `super("save", "server.commands.editprefab.save.desc")`
- **ctor** `thenAccept(unused -> { /* */ IntArrayList<Integer> intArrayList = new IntArrayList()`
- **ctor** `toString()`
- **ctor** `toString()`
- **ctor** `translation("server.commands.editprefab.notInEditSession")`
- **ctor** `translation("server.builderTools.attemptedToSaveOutsidePrefabsDir")`
- **ctor** `withFlagArg("noEntities", "server.commands.editprefab.save.noEntities.desc")`
- **ctor** `withFlagArg("empty", "server.commands.editprefab.save.empty.desc")`
- **ctor** `withFlagArg("confirm", "server.commands.editprefab.save.confirm.desc")`


# builtin/buildertools/prefabeditor/PrefabEditorCreationSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/PrefabEditorCreationSettings.java`

## Types

### class `PrefabEditorCreationSettings`

```java
public class PrefabEditorCreationSettings implements PrefabEditorCreationContext, JsonAssetWithMap<String, DefaultAssetMap<String, PrefabEditorCreationSettings>> /* */
```

#### Fields

- `PrefabAlignment alignment`  
  _private_
- `PrefabEditorCreationSettings>> ASSET_STORE`
- `return ASSET_STORE`
- `int blocksAboveSurface`  
  _private_
- `int blocksBetweenEachPrefab`  
  _private_
- `PrefabEditorCreationSettings> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `boolean enableWorldTicking`  
  _private_
- `String environment`  
  _private_
- `String firstComponent`
- `String firstComponent`
- `String grassTint`  
  _private_
- `Message header`
- `String id`  
  _private_
- `return inputPath`
- `return inputPath`
- `boolean loadChildren`  
  _private_
- `boolean loadEntities`  
  _private_
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `int pasteYLevelGoal`  
  _private_
- `Player player`  
  _transient_
- `PlayerRef playerRef`  
  _transient_
- `List<Path> prefabPaths`  
  _transient_
- `PrefabRootDirectory prefabRootDirectory`  
  _private_
- `boolean recursive`  
  _private_
- `int RECURSIVE_SEARCH_MAX_DEPTH`  
  _final_
- `String relativePath`
- `String relativePath`
- `Path resolvedDir`
- `Path resolvedPath`
- `Path rootPath`
- `Path rootPath`
- `PrefabRowSplitMode rowSplitMode`  
  _private_
- `PrefabStackingAxis stackingAxis`  
  _private_
- `return this`
- `throw throwable`
- `List<String> unprocessedPrefabPaths`  
  _private_
- `Set<Message> values`
- `Stream<Path> walk`
- `WorldGenType worldGenType`  
  _private_

#### Methods / Constructors

- **ctor** `add(resolvedPath)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `build()`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **ctor** `clear()`
- **ctor** `close()`
- **ctor** `close()`
- **method** `PrefabEditorCreationContext finishProcessing(Player editor, PlayerRef playerRef, boolean creatingNewPrefab)`
- **ctor** `for(String inputPrefabName : this.unprocessedPrefabPaths)`
- **ctor** `for(Path processedPrefabPath : this.prefabPaths)`
- **ctor** `forEach(this.prefabPaths::add)`
- **method** `PrefabAlignment getAlignment()`  
  _public_
- **method** `PrefabEditorCreationSettings> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `PrefabEditorCreationSettings>> getAssetStore()`
- **ctor** `getAssetStore(PrefabEditorCreationSettings.class)`
- **method** `int getBlocksAboveSurface()`  
  _public_
- **method** `int getBlocksBetweenEachPrefab()`  
  _public_
- **method** `Player getEditor()`  
  _public_
- **method** `PlayerRef getEditorRef()`  
  _public_
- **method** `String getEnvironment()`  
  _public_
- **method** `String getGrassTint()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `int getPasteLevelGoal()`  
  _public_
- **method** `int getPasteYLevelGoal()`  
  _public_
- **ctor** `getPrefabPath()`
- **ctor** `getPrefabPath()`
- **method** `List<Path> getPrefabPaths()`  
  _public_
- **method** `PrefabRootDirectory getPrefabRootDirectory()`  
  _public_
- **ctor** `getRelativePathForInput(inputPrefabName)`
- **ctor** `getRelativePathForInput(inputPrefabName)`
- **method** `String getRelativePathForInput(@Nonnull String inputPath)`  
  _private_
- **method** `PrefabRowSplitMode getRowSplitMode()`  
  _public_
- **method** `PrefabStackingAxis getStackingAxis()`  
  _public_
- **method** `List<String> getUnprocessedPrefabPaths()`  
  _public_
- **method** `WorldGenType getWorldGenType()`  
  _public_
- **ctor** `if(!creatingNewPrefab)`
- **ctor** `if(this.prefabRootDirectory != PrefabRootDirectory.ASSET)`
- **ctor** `if(this.prefabRootDirectory != PrefabRootDirectory.ASSET)`
- **method** `boolean isLoadChildren()`  
  _public_
- **method** `boolean isRecursive()`  
  _public_
- **method** `boolean isWorldTickingEnabled()`  
  _public_
- **method** `CompletableFuture<PrefabEditorCreationSettings> load(@Nonnull String name)`  
  _static_
- **method** `boolean loadChildPrefabs()`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `public PrefabEditorCreationSettings(PrefabRootDirectory prefabRootDirectory, List<String> unprocessedPrefabPaths, int pasteYLevelGoal, int blocksBetweenEachPrefab, WorldGenType worldGenType, int blocksAboveSurface, PrefabStackingAxis stackingAxis, PrefabAlignment alignment, boolean recursive, boolean loadChildren, boolean loadEntities, boolean enableWorldTicking, PrefabRowSplitMode rowSplitMode, String environment, String grassTint)`
- **method** `private PrefabEditorCreationSettings()`
- **ctor** `prefabsPath()`
- **ctor** `printStackTrace()`
- **ctor** `printStackTrace()`
- **ctor** `printStackTrace()`
- **ctor** `replace('/', File.separatorChar)`
- **ctor** `replace('\\', File.separatorChar)`
- **ctor** `requireNonNull(this.prefabPaths)`
- **ctor** `resolve(relativePath)`
- **ctor** `resolve(relativePath)`
- **ctor** `resolveRootPathForInput(inputPrefabName)`
- **ctor** `resolveRootPathForInput(inputPrefabName)`
- **method** `Path resolveRootPathForInput(@Nonnull String inputPath)`  
  _private_
- **method** `CompletableFuture<Void> save(@Nonnull String name, PrefabEditorCreationSettings settings)`  
  _static_
- **method** `boolean shouldLoadEntities()`  
  _public_
- **method** `boolean stringEndsWithPrefabPath(@Nonnull String input)`  
  _static_
- **ctor** `stripQuotes(inputPrefabName)`
- **ctor** `translation("server.commands.editprefab.noPrefabsInPath")`
- **ctor** `walk(resolvedDir, this.recursive ? 10 : 1, new java.nio.file.FileVisitOption[0])`


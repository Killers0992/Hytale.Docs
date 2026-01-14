# server/core/command/commands/utility/ConvertPrefabsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/ConvertPrefabsCommand.java`

## Types

### class `ConvertPrefabsCommand`

```java
public class ConvertPrefabsCommand extends AbstractAsyncCommand
```

#### Fields

- `CompletableFuture[] arrayOfCompletableFuture`
- `Path assetPath`
- `List<Path> batch`
- `int BATCH_SIZE`  
  _final_
- `int batchEnd`
- `int batchIndex`
- `boolean blocks`
- `FlagArg blocksFlag`  
  _final_
- `CompletableFuture<?> completableFuture`
- `CompletableFuture<?> completableFuture1`
- `WorldConfig config`
- `CompletableFuture<World> conversionWorldFuture`
- `World defaultWorld`
- `long DELAY_BETWEEN_BATCHES_MS`  
  _final_
- `boolean destructive`
- `FlagArg destructiveFlag`  
  _final_
- `boolean entities`
- `FlagArg entitiesFlag`  
  _final_
- `String FAILED_TO_FIND_BLOCK`  
  _final_
- `boolean filler`
- `FlagArg fillerFlag`  
  _final_
- `Message header`
- `int i`
- `String message`
- `Message MESSAGE_COMMANDS_CONVERT_PREFABS_DEFAULT_WORLD_NULL`  
  _final_
- `Message MESSAGE_COMMANDS_CONVERT_PREFABS_FAILED`  
  _final_
- `BsonDocument newDocument`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `ObjectArrayList objectArrayList1`
- `ObjectArrayList objectArrayList2`
- `Path path`
- `OptionalArg<String> pathArg`  
  _final_
- `BlockSelection prefab`
- `return prefab`
- `List<Path> prefabPaths`
- `boolean relative`
- `FlagArg relativeFlag`  
  _final_
- `CompletableFuture<Void> result`
- `return result`
- `DefaultArg<String> storeArg`  
  _final_
- `String storeOption`
- `Stream<Path> stream`
- `throw throwable`
- `String UNABLE_TO_LOAD_MODEL`  
  _final_
- `Universe universe`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `catch(IOException e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **method** `CompletableFuture<Void> convertPath(@Nonnull Path assetPath, boolean blocks, boolean filler, boolean relative, boolean entities, boolean destructive, @Nonnull List<String> failed, @Nonnull List<String> skipped)`  
  _private_
- **method** `public ConvertPrefabsCommand()`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(int i = 0; i < prefabPaths.size()`
- **ctor** `get(context)`
- **ctor** `get()`
- **ctor** `getAssetPrefabsPath()`
- **ctor** `getDefaultWorld()`
- **ctor** `getServerPrefabsPath()`
- **ctor** `getWorldGenPrefabsPath()`
- **ctor** `if(defaultWorld == null)`
- **ctor** `if(entities || blocks)`
- **ctor** `if(conversionWorldFuture != null)`
- **ctor** `if(batchIndex > 0)`
- **ctor** `if(filler)`
- **ctor** `if(relative)`
- **ctor** `if(message != null)`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `of("", new String[0])`
- **ctor** `printStackTrace()`
- **method** `CompletableFuture<Void> processPrefab(@Nonnull Path path, boolean blocks, boolean filler, boolean relative, boolean entities, boolean destructive, @Nullable CompletableFuture<World> conversionWorldFuture, @Nonnull List<String> failed, @Nonnull List<String> skipped)`  
  _private_
- **method** `CompletableFuture<Void> processPrefabsInBatches(@Nonnull List<Path> prefabPaths, boolean blocks, boolean filler, boolean relative, boolean entities, boolean destructive, @Nullable CompletableFuture<World> conversionWorldFuture, @Nonnull List<String> failed, @Nonnull List<String> skipped)`  
  _private_
- **ctor** `relativize()`
- **method** `void sendCompletionMessages(@Nonnull CommandContext context, @Nonnull Path assetPath, @Nonnull List<String> failed, @Nonnull List<String> skipped)`  
  _private_
- **ctor** `sendMessage(MESSAGE_COMMANDS_CONVERT_PREFABS_DEFAULT_WORLD_NULL)`
- **ctor** `sneakyThrow(e)`
- **ctor** `sneakyThrow(e)`
- **ctor** `subList(i, batchEnd)`
- **ctor** `super("convertprefabs", "server.commands.convertprefabs.desc")`
- **ctor** `switch(storeOption)`
- **ctor** `thenApply(_v -> { /* */ sendCompletionMessages(context, assetPath, failed, skipped)`
- **ctor** `thenApply(document -> { /* */ BlockSelection prefab = SelectionPrefabSerializer.deserialize(document)`
- **ctor** `thenCompose(prefab -> { /* */ BsonDocument newDocument = SelectionPrefabSerializer.serialize(prefab)`
- **ctor** `toArray(x$0 -> new CompletableFuture[x$0])`
- **ctor** `translation("server.commands.convertprefabs.failed")`
- **ctor** `translation("server.commands.convertprefabs.defaultWorldNull")`
- **ctor** `translation("server.commands.convertprefabs.skipped")`
- **ctor** `tryFixFiller(destructive)`
- **ctor** `walk(assetPath, FileUtil.DEFAULT_WALK_TREE_OPTIONS_ARRAY)`
- **ctor** `withFlagArg("blocks", "server.commands.convertprefabs.blocks.desc")`
- **ctor** `withFlagArg("filler", "server.commands.convertprefabs.filler.desc")`
- **ctor** `withFlagArg("relative", "server.commands.convertprefabs.relative.desc")`
- **ctor** `withFlagArg("entities", "server.commands.convertprefabs.entities.desc")`
- **ctor** `withFlagArg("destructive", "server.commands.convertprefabs.destructive.desc")`
- **method** `new WorldConfig()`
- **ctor** `writeDocument(path, newDocument, false)`


# server/core/command/commands/world/worldgen/WorldGenReloadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/worldgen/WorldGenReloadCommand.java`

## Types

### class `WorldGenReloadCommand`

```java
public class WorldGenReloadCommand extends AbstractAsyncWorldCommand
```

#### Fields

- `ChunkStore chunkComponentStore`
- `ChunkStore chunkComponentStore`
- `LongSet chunkIndexes`
- `LongIterator chunkIterator`
- `Store<ChunkStore> chunkStore`
- `FlagArg clearArg`  
  _final_
- `Store<ChunkStore> componentStore`
- `AtomicInteger counter`
- `ChunkSavingSystems.Data data`
- `ObjectArrayList<CompletableFuture<Void>> futures`
- `long index`
- `long index`
- `AtomicBoolean IS_RUNNING`  
  _final_
- `LongIterator iterator`
- `Message MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_ABORT`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_RELOAD_ALREADY_IN_PROGRESS`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_RELOAD_CHUNK_SAVING_DISABLED`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_RELOAD_CHUNK_SAVING_ENABLED`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_RELOAD_COMPLETE`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_RELOAD_DELETING_CHUNKS`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_RELOAD_REGENERATING_LOADED_CHUNKS`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_RELOAD_STARTED`  
  _final_
- `Message MKESSAGE_COMMANDS_WORLD_GEN_RELOAD_CHUNK_SAVING_ENABLED`  
  _final_
- `ObjectArrayList<CompletableFuture<?>> regenerateFutures`
- `ChunkSavingSystems.Data saveData`
- `IChunkSaver saver`
- `double total`
- `WorldConfig worldConfig`
- `IWorldGen worldGen`
- `IWorldMap worldMap`
- `int x`
- `int z`

#### Methods / Constructors

- **method** `new AtomicBoolean(false)`
- **ctor** `catch(WorldGenLoadException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **method** `return clearChunks(context, world)`
- **method** `CompletableFuture<Void> clearChunks(@Nonnull CommandContext context, @Nonnull World world)`  
  _static_
- **ctor** `clearSaveQueue()`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context, @Nonnull World world)`  
  _protected_
- **ctor** `getChunkIndexes()`
- **ctor** `getChunkStore()`
- **ctor** `getChunkStore()`
- **ctor** `getGenerator()`
- **ctor** `getGenerator(world)`
- **ctor** `getIndexes()`
- **ctor** `getResource(ChunkStore.SAVE_RESOURCE)`
- **ctor** `getResource(ChunkStore.SAVE_RESOURCE)`
- **ctor** `getSaver()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorldConfig()`
- **ctor** `if(saver == null)`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `log("Failed to load WorldGen!")`
- **ctor** `log("Exception when trying to load WorldGen!")`
- **ctor** `log("Failed to get chunk indexes for clearing!")`
- **ctor** `markChanged()`
- **ctor** `nextLong()`
- **ctor** `nextLong()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_GEN_RELOAD_ALREADY_IN_PROGRESS)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_GEN_RELOAD_STARTED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_ABORT)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_GEN_RELOAD_COMPLETE)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_GEN_RELOAD_CHUNK_SAVING_DISABLED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_GEN_RELOAD_DELETING_CHUNKS)`
- **ctor** `sendMessage(MKESSAGE_COMMANDS_WORLD_GEN_RELOAD_CHUNK_SAVING_ENABLED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_GEN_RELOAD_CHUNK_SAVING_ENABLED)`
- **ctor** `set(false)`
- **ctor** `setDefaultSpawnProvider(worldGen)`
- **ctor** `setGenerator(worldGen)`
- **ctor** `setGenerator(worldMap)`
- **ctor** `size()`
- **ctor** `sneakyThrow(e)`
- **ctor** `super("reload", "server.commands.worldgen.reload.desc")`
- **ctor** `thenComposeAsync(indexes -> { /* */ AtomicInteger counter = new AtomicInteger()`
- **ctor** `thenComposeAsync(aVoid -> { /* */ context.sendMessage(MESSAGE_COMMANDS_WORLD_GEN_RELOAD_REGENERATING_LOADED_CHUNKS)`
- **ctor** `translation("server.commands.worldgen.reload.started")`
- **ctor** `translation("server.commands.worldgen.reload.complete")`
- **ctor** `translation("server.commands.worldgen.reload.chunkSavingDisabled")`
- **ctor** `translation("server.commands.worldgen.reload.deletingChunks")`
- **ctor** `translation("server.commands.worldgen.reload.chunkSavingEnabled")`
- **ctor** `translation("server.commands.worldgen.reload.regeneratingLoadedChunks")`
- **ctor** `translation("server.commands.worldgen.reload.chunkSavingEnabled")`
- **ctor** `translation("server.commands.worldgen.reload.alreadyInProgress")`
- **ctor** `translation("server.commands.worldgen.reload.abort")`
- **ctor** `withFlagArg("clear", "server.commands.worldgen.reload.clear.desc")`
- **method** `public WorldGenReloadCommand()`
- **ctor** `xOfChunkIndex(index)`
- **ctor** `zOfChunkIndex(index)`


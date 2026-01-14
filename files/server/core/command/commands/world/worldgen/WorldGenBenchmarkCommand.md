# server/core/command/commands/world/worldgen/WorldGenBenchmarkCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/worldgen/WorldGenBenchmarkCommand.java`

## Types

### class `WorldGenBenchmarkCommand`

```java
public class WorldGenBenchmarkCommand extends CommandBase /* */
```

#### Fields

- `IBenchmarkableWorldGen benchmarkableWorldGen`
- `int chunkCount`
- `Vector2i corner1`
- `Vector2i corner2`
- `Set<CompletableFuture<GeneratedChunk>> currentChunks`
- `String duration`
- `File file`
- `String fileName`
- `File folder`
- `CompletableFuture<GeneratedChunk> future`
- `FileWriter fw`
- `LongArrayList generatingChunks`
- `int i`
- `long index`
- `AtomicBoolean IS_RUNNING`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_ABORT`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_ALREADY_IN_PROGRESS`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_BENCHMARK_NOT_SUPPORTED`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_DONE`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_PROGRESS`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_SAVE_DONE`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_SAVE_FAILED`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_SAVING`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_STARTED`  
  _final_
- `long nextBroadcast`
- `RequiredArg<Vector2i> pos1Arg`  
  _final_
- `RequiredArg<Vector2i> pos2Arg`  
  _final_
- `int seed`
- `OptionalArg<Integer> seedArg`  
  _final_
- `long startTime`
- `long thisTime`
- `World world`
- `OptionalArg<World> worldArg`  
  _final_
- `IWorldGen worldGen`
- `String worldName`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `add(future)`
- **ctor** `addSuppressed(x2)`
- **method** `new AtomicBoolean(false)`
- **ctor** `catch(Throwable t$)`
- **ctor** `catch(Exception e)`
- **ctor** `chunkCoordinate(corner1.x)`
- **ctor** `chunkCoordinate(corner2.x)`
- **ctor** `chunkCoordinate(corner2.x)`
- **ctor** `chunkCoordinate(corner1.x)`
- **ctor** `chunkCoordinate(corner1.y)`
- **ctor** `chunkCoordinate(corner2.y)`
- **ctor** `chunkCoordinate(corner2.y)`
- **ctor** `chunkCoordinate(corner1.y)`
- **ctor** `close()`
- **ctor** `close()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `new File("quantification")`
- **method** `new File("quantification" + File.separator + fileName)`
- **method** `new FileWriter(file)`
- **ctor** `for(int x = minX; x <= maxX; x++)`
- **ctor** `for(int z = minZ; z <= maxZ; z++)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getGenerator()`
- **ctor** `getName()`
- **ctor** `getProcessed(context)`
- **ctor** `getSeed()`
- **ctor** `if(worldGen instanceof IBenchmarkableWorldGen)`
- **ctor** `if(corner1.x < corner2.x)`
- **ctor** `if(corner1.y < corner2.y)`
- **ctor** `if(thisTime >= nextBroadcast)`
- **ctor** `log("Failed to save worldgen benchmark report!")`
- **method** `new LongArrayList()`
- **ctor** `mkdirs()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `removeIf(CompletableFuture::isDone)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_ALREADY_IN_PROGRESS)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_BENCHMARK_NOT_SUPPORTED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_GEN_BENCHMARK_ABORT)`
- **ctor** `set(false)`
- **ctor** `size()`
- **ctor** `size()`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `stop()`
- **ctor** `super("benchmark", "server.commands.worldgenbenchmark.desc")`
- **ctor** `translation("server.commands.worldgenbenchmark.saving")`
- **ctor** `translation("server.commands.worldgenbenchmark.done")`
- **ctor** `translation("server.commands.worldgenbenchmark.saveFailed")`
- **ctor** `translation("server.commands.worldgenbenchmark.saveDone")`
- **ctor** `translation("server.commands.worldgenbenchmark.progress")`
- **ctor** `translation("server.commands.worldgenbenchmark.started")`
- **ctor** `translation("server.commands.worldgenbenchmark.abort")`
- **ctor** `translation("server.commands.worldgenbenchmark.benchmarkNotSupported")`
- **ctor** `translation("server.commands.worldgenbenchmark.alreadyInProgress")`
- **ctor** `withRequiredArg("pos1", "server.commands.worldgenbenchmark.pos1.desc", ArgTypes.VECTOR2I)`
- **ctor** `withRequiredArg("pos2", "server.commands.worldgenbenchmark.pos2.desc", ArgTypes.VECTOR2I)`
- **method** `public WorldGenBenchmarkCommand()`


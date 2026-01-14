# builtin/hytalegenerator/plugin/HytaleGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/plugin/HytaleGenerator.java`

## Types

### class `HytaleGenerator`

```java
public class HytaleGenerator extends JavaPlugin
```

#### Fields

- `List<BiomeType> allBiomes`
- `List<Integer> allRuntimes`
- `Set<Integer> allRuntimes`
- `return allRuntimes`
- `AssetManager assetManager`  
  _private_
- `Runnable assetReloadListener`  
  _private_
- `int availableProcessors`
- `NParametrizedBufferType biome_bufferType`
- `NParametrizedBufferType biomeDistance_bufferType`
- `int biomeEdgeRadius`
- `BiomeMap<SolidMaterial> biomeMap`
- `double bufferCapacityFactor`
- `int bufferTypeIndexCounter`
- `Semaphore chunkGenerationSemaphore`  
  _final_
- `int concurrency`  
  _private_
- `int concurrencySetting`
- `ThreadPoolExecutor concurrentExecutor`  
  _private_
- `NBufferType entityInput_bufferType`
- `NBufferType entityOutput_bufferType`
- `ChunkGenerator generator`
- `NStagedChunkGenerator generator`
- `return generator`
- `ChunkGenerator generator`
- `NStagedChunkGenerator.Builder generatorBuilder`
- `BuilderCodec<HandleProvider> generatorProvider`
- `ChunkGenerator> generators`
- `int i`
- `int interpolationRadius`
- `ExecutorService mainExecutor`  
  _private_
- `NParametrizedBufferType material0_bufferType`
- `int materialBufferIndexCounter`
- `MaterialCache materialCache`
- `NParametrizedBufferType materialInput_bufferType`
- `NParametrizedBufferType materialOutput_bufferType`
- `int MAX_BIOME_DISTANCE_RADIUS`
- `int maxDistance`
- `NBiomeDistanceStage nBiomeDistanceStage`
- `NBiomeStage nBiomeStage`
- `NEnvironmentStage nEnvironmentStage`
- `int newConcurrency`
- `NPropStage nPropStage`
- `NPropStage nPropStage`
- `NStagedChunkGenerator nStagedChunkGenerator`
- `NTerrainStage nTerrainStage`
- `NTintStage nTintStage`
- `return r`
- `int runtime`
- `int runtime`
- `String runtimeString`
- `String runtimeString`
- `SeedBox seed`
- `SettingsAsset settingsAsset`
- `Set<Integer> statsCheckpoints`
- `Thread t`
- `return t`
- `double targetPlayerCount`
- `double targetViewDistance`
- `int value`
- `return value`
- `WorkerIndexer workerIndexer`
- `WorldStructureAsset worldStructureAsset`

#### Methods / Constructors

- **ctor** `acquireUninterruptibly()`
- **ctor** `acquireUninterruptibly()`
- **ctor** `allPossibleValues()`
- **ctor** `availableProcessors()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `Builder()`
- **ctor** `catch(InterruptedException e)`
- **ctor** `cleanUp()`
- **ctor** `clear()`
- **method** `NStagedChunkGenerator createStagedChunkGenerator(@Nonnull ChunkRequest.GeneratorProfile generatorProfile, @Nonnull WorldStructureAsset worldStructureAsset, @Nonnull SettingsAsset settingsAsset)`  
  _public_
- **ctor** `createStagedChunkGenerator(profile, worldStructureAsset, settingsAsset)`
- **ctor** `for(BiomeType biome : biomes)`
- **ctor** `get(profile)`
- **method** `Set<Integer> getAllPossibleRuntimeIndices(@Nonnull List<BiomeType> biomes)`  
  _static_
- **ctor** `getConcurrency(settingsAsset)`
- **method** `int getConcurrency(@Nonnull SettingsAsset settingsAsset)`  
  _static_
- **ctor** `getCustomConcurrency()`
- **method** `ChunkGenerator getGenerator(@Nonnull ChunkRequest.GeneratorProfile profile)`  
  _private_
- **ctor** `getSettingsAsset()`
- **method** `public HytaleGenerator(@Nonnull JavaPluginInit init)`
- **ctor** `if(this.mainExecutor == null)`
- **ctor** `if(this.assetReloadListener == null)`
- **ctor** `if(e == null)`
- **ctor** `if(generator == null)`
- **ctor** `if(worldStructureAsset == null)`
- **ctor** `if(settingsAsset == null)`
- **ctor** `if(this.mainExecutor == null)`
- **ctor** `if(concurrencySetting < 1)`
- **ctor** `if(concurrencySetting > availableProcessors)`
- **ctor** `info("Reloaded HytaleGenerator.")`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **method** `void loadExecutors(@Nonnull SettingsAsset settingsAsset)`  
  _private_
- **method** `new MaterialCache()`
- **ctor** `max(interpolationRadius, biomeEdgeRadius)`
- **ctor** `max(availableProcessors, 1)`
- **method** `new NBiomeDistanceStage("BiomeDistanceStage", biome_bufferType, biomeDistance_bufferType, maxDistance)`
- **method** `new NBufferType("Entity" + materialBufferIndexCounter, bufferTypeIndexCounter++, NEntityBuffer.class, NEntityBuffer::new)`
- **method** `new NEnvironmentStage("EnvironmentStage", biome_bufferType, generatorBuilder.ENVIRONMENT_OUTPUT_BUFFER_TYPE)`
- **ctor** `newSingleThreadExecutor()`
- **ctor** `newSingleThreadExecutor()`
- **method** `new NPropStage("PropStage" + runtimeString, biome_bufferType, biomeDistance_bufferType, materialInput_bufferType, entityInput_bufferType, materialOutput_bufferType, entityOutput_bufferType, materialCache, allBiomes, runtime)`
- **method** `new NPropStage("PropStage" + runtimeString, biome_bufferType, biomeDistance_bufferType, materialInput_bufferType, entityInput_bufferType, generatorBuilder.MATERIAL_OUTPUT_BUFFER_TYPE, generatorBuilder.ENTITY_OUTPUT_BUFFER_TYPE, materialCache, allBiomes, runtime)`
- **method** `new NTerrainStage("TerrainStage", biome_bufferType, biomeDistance_bufferType, material0_bufferType, interpolationRadius, materialCache, workerIndexer)`
- **method** `new NTintStage("TintStage", biome_bufferType, generatorBuilder.TINT_OUTPUT_BUFFER_TYPE)`
- **ctor** `put(profile, nStagedChunkGenerator)`
- **ctor** `registerReloadListener(this.assetReloadListener)`
- **ctor** `release()`
- **ctor** `release()`
- **method** `void reloadGenerators()`  
  _private_
- **method** `new RuntimeException(e)`
- **method** `new Semaphore(1)`
- **ctor** `setDaemon(true)`
- **ctor** `setPriority(1)`
- **method** `void setup()`  
  _protected_
- **ctor** `shutdown()`
- **method** `void start()`  
  _protected_
- **ctor** `start()`
- **method** `CompletableFuture<GeneratedChunk> submitChunkRequest(@Nonnull ChunkRequest request)`  
  _public_
- **ctor** `super(init)`
- **method** `new Thread(r, "HytaleGenerator-Worker")`
- **ctor** `toString(runtime)`
- **ctor** `toString(runtime)`
- **ctor** `warning("World Structure asset not loaded.")`
- **ctor** `warning("Settings asset not found.")`
- **ctor** `warning("Concurrency setting " + concurrencySetting + " exceeds available processors " + availableProcessors)`
- **method** `new WorkerIndexer(this.concurrency)`


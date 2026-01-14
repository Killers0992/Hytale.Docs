# server/core/universe/world/WorldConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/WorldConfig.java`

## Types

### class `WorldConfig`

```java
public class WorldConfig
```

#### Fields

- `boolean canSaveChunks`  
  _private_
- `boolean canUnloadChunks`  
  _private_
- `ChunkConfig chunkConfig`  
  _private_
- `IChunkStorageProvider chunkStorageProvider`  
  _private_
- `ClientEffectWorldSettings clientEffects`  
  _private_
- `BuilderCodec<WorldConfig> CODEC`  
  _final_
- `BuilderCodec<ChunkConfig> CODEC`  
  _final_
- `WorldConfig config`
- `Integer daytimeDurationSecondsOverride`  
  _private_
- `DeathConfig deathConfigOverride`  
  _private_
- `Box2D DEFAULT_PREGENERATE_REGION`  
  _final_
- `ISpawnProvider defaultSpawnProvider`  
  _transient_
- `boolean deleteOnRemove`  
  _private_
- `boolean deleteOnUniverseStart`  
  _private_
- `String displayName`  
  _private_
- `BsonDocument document`
- `String forcedWeather`  
  _private_
- `GameMode gameMode`  
  _private_
- `String gameplayConfig`  
  _private_
- `Instant gameTime`  
  _private_
- `AtomicBoolean hasChanged`  
  _transient_
- `int INITIAL_GAME_DAY_START_HOUR`  
  _final_
- `int INITIAL_GAME_DAY_START_MINS`  
  _final_
- `boolean isAllNPCFrozen`  
  _private_
- `boolean isBlockTicking`  
  _private_
- `boolean isCompassUpdating`  
  _private_
- `boolean isFallDamageEnabled`  
  _private_
- `boolean isGameTimePaused`  
  _private_
- `boolean isObjectiveMarkersEnabled`  
  _private_
- `boolean isPvpEnabled`  
  _private_
- `boolean isSavingConfig`  
  _transient_
- `boolean isSavingPlayers`  
  _private_
- `boolean isSpawningNPC`  
  _private_
- `boolean isSpawnMarkersEnabled`  
  _private_
- `boolean isTicking`  
  _private_
- `Box2D keepLoadedRegion`  
  _private_
- `Integer nighttimeDurationSecondsOverride`  
  _private_
- `MapKeyMapCodec<Object> PLUGIN_CODEC`  
  _final_
- `MapKeyMapCodec.TypeMap<Object> pluginConfig`  
  _protected_
- `Box2D pregenerateRegion`  
  _private_
- `SemverRange> requiredPlugins`
- `IResourceStorageProvider resourceStorageProvider`  
  _private_
- `boolean saveNewChunks`  
  _private_
- `long seed`  
  _private_
- `ISpawnProvider spawnProvider`  
  _private_
- `MapKeyMapCodec.TypeMap<Object> temp`
- `UUID uuid`  
  _private_
- `int VERSION`  
  _final_
- `IWorldGenProvider worldGenProvider`  
  _private_
- `IWorldMapProvider worldMapProvider`  
  _private_

#### Methods / Constructors

- **method** `new AtomicBoolean()`
- **ctor** `build()`
- **ctor** `build()`
- **method** `boolean canSaveChunks()`  
  _public_
- **method** `boolean canUnloadChunks()`  
  _public_
- **method** `new ChunkConfig()`
- **method** `new ClientEffectWorldSettings()`
- **method** `boolean consumeHasChanged()`  
  _public_
- **ctor** `currentTimeMillis()`
- **ctor** `emptyMap()`
- **method** `String formatDisplayName(@Nonnull String name)`  
  _static_
- **ctor** `getAndSet(false)`
- **method** `ChunkConfig getChunkConfig()`  
  _public_
- **method** `IChunkStorageProvider getChunkStorageProvider()`  
  _public_
- **method** `ClientEffectWorldSettings getClientEffects()`  
  _public_
- **method** `Integer getDaytimeDurationSecondsOverride()`  
  _public_
- **method** `DeathConfig getDeathConfigOverride()`  
  _public_
- **ctor** `getDefault()`
- **ctor** `getDefault()`
- **ctor** `getDefault()`
- **ctor** `getDefault()`
- **method** `String getDisplayName()`  
  _public_
- **method** `String getForcedWeather()`  
  _public_
- **method** `GameMode getGameMode()`  
  _public_
- **ctor** `getGameMode()`
- **method** `String getGameplayConfig()`  
  _public_
- **method** `Instant getGameTime()`  
  _public_
- **method** `Box2D getKeepLoadedRegion()`  
  _public_
- **method** `Integer getNighttimeDurationSecondsOverride()`  
  _public_
- **method** `MapKeyMapCodec.TypeMap<Object> getPluginConfig()`  
  _public_
- **method** `Box2D getPregenerateRegion()`  
  _public_
- **method** `SemverRange> getRequiredPlugins()`
- **method** `IResourceStorageProvider getResourceStorageProvider()`  
  _public_
- **method** `long getSeed()`  
  _public_
- **method** `ISpawnProvider getSpawnProvider()`  
  _public_
- **method** `UUID getUuid()`  
  _public_
- **method** `IWorldGenProvider getWorldGenProvider()`  
  _public_
- **method** `IWorldMapProvider getWorldMapProvider()`  
  _public_
- **method** `boolean isAllNPCFrozen()`  
  _public_
- **method** `boolean isBlockTicking()`  
  _public_
- **method** `boolean isCompassUpdating()`  
  _public_
- **method** `boolean isDeleteOnRemove()`  
  _public_
- **method** `boolean isDeleteOnUniverseStart()`  
  _public_
- **method** `boolean isFallDamageEnabled()`  
  _public_
- **method** `boolean isGameTimePaused()`  
  _public_
- **method** `boolean isObjectiveMarkersEnabled()`  
  _public_
- **method** `boolean isPvpEnabled()`  
  _public_
- **method** `boolean isSavingConfig()`  
  _public_
- **method** `boolean isSavingPlayers()`  
  _public_
- **method** `boolean isSpawningNPC()`  
  _public_
- **method** `boolean isSpawnMarkersEnabled()`  
  _public_
- **method** `boolean isTicking()`  
  _public_
- **method** `CompletableFuture<WorldConfig> load(@Nonnull Path path)`  
  _static_
- **method** `new MapKeyMapCodec(false)`
- **ctor** `markChanged()`
- **method** `void markChanged()`  
  _public_
- **ctor** `normalize()`
- **ctor** `normalize()`
- **ctor** `normalize()`
- **ctor** `normalize()`
- **ctor** `plus(30L, ChronoUnit.MINUTES)`
- **ctor** `randomUUID()`
- **ctor** `replaceAll("_", " ")`
- **method** `CompletableFuture<Void> save(@Nonnull Path path, WorldConfig worldConfig)`  
  _static_
- **ctor** `set(true)`
- **method** `void setBlockTicking(boolean ticking)`  
  _public_
- **method** `void setCanSaveChunks(boolean savingChunks)`  
  _public_
- **method** `void setCanUnloadChunks(boolean unloadingChunks)`  
  _public_
- **method** `void setChunkConfig(@Nonnull ChunkConfig chunkConfig)`  
  _public_
- **method** `void setChunkStorageProvider(IChunkStorageProvider chunkStorageProvider)`  
  _public_
- **method** `void setClientEffects(ClientEffectWorldSettings clientEffects)`  
  _public_
- **method** `void setCompassUpdating(boolean compassUpdating)`  
  _public_
- **method** `void setDefaultSpawnProvider(@Nonnull IWorldGen generator)`  
  _public_
- **method** `void setDeleteOnRemove(boolean deleteOnRemove)`  
  _public_
- **method** `void setDeleteOnUniverseStart(boolean deleteOnUniverseStart)`  
  _public_
- **method** `void setDisplayName(String name)`  
  _public_
- **method** `void setForcedWeather(String forcedWeather)`  
  _public_
- **method** `void setGameMode(GameMode gameMode)`  
  _public_
- **method** `void setGameplayConfig(String gameplayConfig)`  
  _public_
- **method** `void setGameTime(Instant gameTime)`  
  _public_
- **method** `void setGameTimePaused(boolean gameTimePaused)`  
  _public_
- **method** `void setIsAllNPCFrozen(boolean allNPCFrozen)`  
  _public_
- **method** `void setIsSpawnMarkersEnabled(boolean spawnMarkersEnabled)`  
  _public_
- **method** `void setKeepLoadedRegion(@Nullable Box2D keepLoadedRegion)`  
  _public_
- **method** `void setObjectiveMarkersEnabled(boolean objectiveMarkersEnabled)`  
  _public_
- **method** `void setPregenerateRegion(@Nullable Box2D pregenerateRegion)`  
  _public_
- **method** `void setPvpEnabled(boolean pvpEnabled)`  
  _public_
- **method** `void setRequiredPlugins(Map<PluginIdentifier, SemverRange> requiredPlugins)`  
  _public_
- **method** `void setResourceStorageProvider(@Nonnull IResourceStorageProvider resourceStorageProvider)`  
  _public_
- **method** `void setSaveNewChunks(boolean saveNewChunks)`  
  _public_
- **method** `void setSavingConfig(boolean savingConfig)`  
  _public_
- **method** `void setSavingPlayers(boolean savingPlayers)`  
  _public_
- **method** `void setSeed(long seed)`  
  _public_
- **method** `void setSpawningNPC(boolean spawningNPC)`  
  _public_
- **method** `void setSpawnProvider(ISpawnProvider spawnProvider)`  
  _public_
- **method** `void setTicking(boolean ticking)`  
  _public_
- **method** `void setUuid(UUID uuid)`  
  _public_
- **method** `void setWorldGenProvider(IWorldGenProvider worldGenProvider)`  
  _public_
- **method** `void setWorldMapProvider(IWorldMapProvider worldMapProvider)`  
  _public_
- **method** `boolean shouldSaveNewChunks()`  
  _public_
- **ctor** `TypeMap(PLUGIN_CODEC)`
- **ctor** `unmodifiableMap(this.requiredPlugins)`
- **method** `public WorldConfig()`
- **method** `new WorldConfig()`
- **method** `private WorldConfig(Void dummy)`
- **ctor** `writeDocument(path, document)`

### class `ChunkConfig`

```java
static class ChunkConfig
```

#### Fields

- `BuilderCodec<ChunkConfig> CODEC`  
  _final_
- `Box2D DEFAULT_PREGENERATE_REGION`  
  _final_
- `Box2D keepLoadedRegion`  
  _private_
- `Box2D pregenerateRegion`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Box2D getKeepLoadedRegion()`  
  _public_
- **method** `Box2D getPregenerateRegion()`  
  _public_
- **ctor** `normalize()`
- **ctor** `normalize()`
- **ctor** `normalize()`
- **ctor** `normalize()`
- **method** `void setKeepLoadedRegion(@Nullable Box2D keepLoadedRegion)`  
  _public_
- **method** `void setPregenerateRegion(@Nullable Box2D pregenerateRegion)`  
  _public_


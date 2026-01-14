# server/core/universe/Universe.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/Universe.java`

## Types

### class `Universe`

```java
public class Universe extends JavaPlugin implements IMessageReceiver, MetricProvider
```

#### Fields

- `Path blockIdMapPath`
- `BsonDocument bsonDocument`
- `ComponentRegistryProxy<ChunkStore> chunkStoreRegistry`
- `ChunkTracker chunkTrackerComponent`
- `CommandRegistry commandRegistry`
- `HytaleServerConfig config`
- `HytaleServerConfig config`
- `WorldConfigProvider.Default default_1`
- `WorldConfigProvider.Default defaultConfigProvider`
- `ComponentRegistryProxy<EntityStore> entityStoreRegistry`
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `PrepareUniverseEvent event`
- `AddWorldEvent event`
- `RemoveWorldEvent event`
- `PlayerConnectEvent event`
- `PlayerDisconnectEvent> eventDispatcher`
- `EventRegistry eventRegistry`
- `PlayerRef existingPlayer`
- `return false`
- `int frequencyMinutes`
- `IndexedStorageChunkStorageProvider.IndexedStorageCache> indexedStorageCacheResourceType`
- `Universe instance`  
  _static_
- `return instance`
- `String> int2ObjectOpenHashMap`
- `Iterator<World> iterator`
- `World lastWorld`
- `String lastWorldName`
- `CompletableFuture<Void> leaveWorld`
- `String> LEGACY_BLOCK_ID_MAP`
- `return LEGACY_BLOCK_ID_MAP`
- `ObjectArrayList<CompletableFuture<?>> loadingWorlds`
- `PluginManifest MANIFEST`  
  _final_
- `SemverRange> map`
- `MetricsRegistry<Universe> METRICS_REGISTRY`  
  _final_
- `String name`
- `String nameLower`
- `String nameLower`
- `String nameLower`
- `Player newPlayer`
- `return null`
- `return null`
- `return null`
- `Player oldPlayer`
- `World oldWorldByName`
- `World oldWorldByUuid`
- `OptionSet optionSet`
- `Path path`  
  _final_
- `Path path`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerConfigData playerConfig`
- `GamePacketHandler playerConnection`
- `GamePacketHandler playerConnection`
- `PlayerRef playerRefComponent`
- `PlayerRef> playerRefComponentType`
- `PlayerRef> players`
- `PlayerStorage playerStorage`  
  _private_
- `PluginManager pluginManager`
- `IWorldGenProvider provider`
- `IChunkStorageProvider provider`
- `IWorldGenProvider> providerCodec`
- `IChunkStorageProvider> providerCodec`
- `Ref<EntityStore> ref`
- `Path savePath`
- `Path savePath`
- `Path savePath`
- `DirectoryStream<Path> stream`
- `World targetWorld`
- `throw throwable`
- `return true`
- `CompletableFuture<Void> universeReady`  
  _private_
- `World> unmodifiableWorlds`
- `UUID uuid`
- `EntityTrackerSystems.EntityViewer viewer`
- `World world`
- `World world`
- `return world`
- `World world`
- `World world`
- `World world`
- `World world`
- `WorldConfigProvider worldConfigProvider`  
  _private_
- `WorldConfigProvider worldConfigProvider`
- `Path worldGenPath`
- `return worldGenPath`
- `String worldName`
- `String worldName`
- `World> worlds`
- `World> worldsByUuid`
- `Path worldsPath`

#### Methods / Constructors

- **method** `CompletableFuture<PlayerRef> addPlayer(@Nonnull Channel channel, @Nonnull String language, @Nonnull ProtocolVersion protocolVersion, @Nonnull UUID uuid, @Nonnull String username, @Nonnull PlayerAuthentication auth, int clientViewRadiusChunks, @Nullable PlayerSkin skin)`  
  _public_
- **ctor** `addSuppressed(throwable1)`
- **method** `CompletableFuture<World> addWorld(@Nonnull String name)`  
  _public_
- **method** `CompletableFuture<World> addWorld(@Nonnull String name, @Nullable String generatorType, @Nullable String chunkStorageType)`  
  _public_
- **ctor** `asDocument()`
- **method** `void broadcastPacket(@Nonnull Packet packet)`  
  _public_
- **method** `void broadcastPacket(@Nonnull Packet... packets)`  
  _public_
- **method** `void broadcastPacketNoCache(@Nonnull Packet packet)`  
  _public_
- **ctor** `build()`
- **ctor** `catch(IOException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(Exception e)`
- **ctor** `cleanup(this)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `complete(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `new ConcurrentModificationException("World with name " + name + " already exists but didn't before! Looks like you have a race condition.")`
- **ctor** `copyFrom(oldPlayer)`
- **ctor** `Default()`
- **ctor** `disconnect("A connection with this account is already in progress")`
- **ctor** `disconnect("No world available to join")`
- **ctor** `disconnectAllPLayers()`
- **method** `void disconnectAllPLayers()`  
  _public_
- **ctor** `dispatch(AllWorldsLoadedEvent.class)`
- **ctor** `dispatchFor(PlayerDisconnectEvent.class)`
- **ctor** `emptyMap()`
- **ctor** `exceptionally(throwable -> { /* */ /* */ throw new RuntimeException("Exception when adding player to universe:", throwable)`
- **ctor** `exceptionally(throwable -> { /* */ /* */ throw new RuntimeException("Exception when adding player to universe:", throwable)`
- **ctor** `finalizePlayerRemoval(playerRef)`
- **ctor** `finalizePlayerRemoval(playerRef)`
- **ctor** `finalizePlayerRemoval(playerRef)`
- **method** `void finalizePlayerRemoval(@Nonnull PlayerRef playerRef)`  
  _private_
- **method** `new GamePacketHandler(channel, protocolVersion, auth)`
- **method** `Universe get()`  
  _static_
- **ctor** `get()`
- **ctor** `get(uuid)`
- **ctor** `get(nameLower)`
- **ctor** `get(nameLower)`
- **ctor** `get(uuid)`
- **ctor** `getChunkStoreRegistry()`
- **ctor** `getCodecFor(generatorType)`
- **ctor** `getCodecFor(chunkStorageType)`
- **ctor** `getCommandRegistry()`
- **ctor** `getConfig()`
- **ctor** `getConfig()`
- **ctor** `getDefaultValue()`
- **ctor** `getDefaultValue()`
- **method** `World getDefaultWorld()`  
  _public_
- **ctor** `getDefaultWorld()`
- **ctor** `getEntityStoreRegistry()`
- **ctor** `getEventRegistry()`
- **method** `IndexedStorageChunkStorageProvider.IndexedStorageCache> getIndexedStorageCacheResourceType()`
- **method** `String> getLegacyBlockIdMap()`
- **ctor** `getOptionSet()`
- **ctor** `getPacketHandler()`
- **method** `Path getPath()`  
  _public_
- **method** `PlayerRef getPlayer(@Nonnull UUID uuid)`  
  _public_
- **method** `PlayerRef getPlayer(@Nonnull String value, @Nonnull NameMatching matching)`  
  _public_
- **method** `PlayerRef getPlayer(@Nonnull String value, @Nonnull Comparator<String> comparator, @Nonnull BiPredicate<String, String> equality)`  
  _public_
- **method** `PlayerRef getPlayerByUsername(@Nonnull String value, @Nonnull NameMatching matching)`  
  _public_
- **method** `PlayerRef getPlayerByUsername(@Nonnull String value, @Nonnull Comparator<String> comparator, @Nonnull BiPredicate<String, String> equality)`  
  _public_
- **ctor** `getPlayerConfigData()`
- **method** `int getPlayerCount()`  
  _public_
- **method** `PlayerRef> getPlayerRefComponentType()`
- **method** `List<PlayerRef> getPlayers()`  
  _public_
- **ctor** `getPlayerStorage()`
- **method** `PlayerStorage getPlayerStorage()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getRequiredPlugins()`
- **method** `CompletableFuture<Void> getUniverseReady()`  
  _public_
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **method** `World getWorld(@Nullable String worldName)`  
  _public_
- **method** `World getWorld(@Nonnull UUID uuid)`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld(lastWorldName)`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorldConfigProvider()`
- **method** `WorldConfigProvider getWorldConfigProvider()`  
  _public_
- **method** `Path getWorldGenPath()`  
  _static_
- **method** `World> getWorlds()`
- **ctor** `hasNext()`
- **ctor** `if(config == null)`
- **ctor** `if(worldConfigProvider == null)`
- **ctor** `if(providerCodec == null)`
- **ctor** `if(providerCodec == null)`
- **ctor** `if(map != null)`
- **ctor** `if(oldWorldByName != null)`
- **ctor** `if(oldWorldByUuid != null)`
- **ctor** `if(throwable != null)`
- **ctor** `if(skin != null)`
- **ctor** `if(entityViewerComponent != null)`
- **ctor** `if(existingPlayer != null)`
- **ctor** `if(world == null)`
- **ctor** `if(lastWorldName != null && lastWorld == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(playerComponent != null)`
- **ctor** `if(error != null)`
- **ctor** `if(Constants.SINGLEPLAYER)`
- **ctor** `if(world == null)`
- **ctor** `if(viewer != null)`
- **method** `new IllegalArgumentException("World " + name + " already exists!")`
- **method** `new IllegalArgumentException("World " + name + " already exists on disk!")`
- **method** `new IllegalArgumentException("Unknown generatorType '" + generatorType + "'")`
- **method** `new IllegalArgumentException("Unknown chunkStorageType '" + chunkStorageType + "'")`
- **method** `new IllegalArgumentException("World " + name + " already exists!")`
- **method** `new IllegalArgumentException("World " + name + " already loaded!")`
- **method** `new IllegalArgumentException("World " + name + " does not exist!")`
- **method** `new IllegalStateException("Server config is not loaded!")`
- **method** `new IllegalStateException("Missing plugin")`
- **ctor** `init(uuid, playerRefComponent)`
- **ctor** `init(uuid, playerRef)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `boolean isWorldLoadable(@Nonnull String name)`  
  _public_
- **ctor** `iterator()`
- **method** `CompletableFuture<World> loadWorld(@Nonnull String name)`  
  _public_
- **method** `CompletableFuture<Void> loadWorldFromStart(@Nonnull Path savePath, @Nonnull String name)`  
  _private_
- **ctor** `log("Backing up universe...")`
- **ctor** `log("Error backing up universe")`
- **ctor** `log("Failed to delete blockIdMap.json")`
- **ctor** `log("Failed to load world: %s", name)`
- **ctor** `log("Skipping loading world '%s' because it already exists!", name)`
- **ctor** `log("Failed to clean up world '%s' after init failure", name)`
- **ctor** `log("Removing world exceptionally: %s", name)`
- **ctor** `log("No players left on singleplayer server shutting down!")`
- **ctor** `log("Owner left the singleplayer server shutting down!")`
- **ctor** `logConnectionTimings(channel, "Load Player Config", Level.FINEST)`
- **ctor** `logConnectionTimings(channel, "Processed Referral", Level.FINEST)`
- **method** `return makeWorld(name, savePath, worldConfig)`
- **method** `CompletableFuture<World> makeWorld(@Nonnull String name, @Nonnull Path savePath, @Nonnull WorldConfig worldConfig)`  
  _public_
- **method** `return makeWorld(name, savePath, worldConfig, true)`
- **method** `CompletableFuture<World> makeWorld(@Nonnull String name, @Nonnull Path savePath, @Nonnull WorldConfig worldConfig, boolean start)`  
  _public_
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `move(blockIdMapPath, path, new CopyOption[] { StandardCopyOption.REPLACE_EXISTING })`
- **ctor** `newDirectoryStream(worldsPath)`
- **ctor** `next()`
- **method** `new NullPointerException("World " + name + " doesn't exist!")`
- **method** `new NullPointerException("World " + name + " doesn't exist!")`
- **method** `new ObjectArrayList()`
- **ctor** `putIfAbsent(uuid, playerRefComponent)`
- **ctor** `registerResource(IndexedStorageChunkStorageProvider.IndexedStorageCache.class, com.hypixel.hytale.server.core.universe.world.storage.provider.IndexedStorageChunkStorageProvider.IndexedStorageCache::new)`
- **ctor** `remove()`
- **ctor** `remove(nameLower)`
- **ctor** `remove(nameLower)`
- **ctor** `remove(uuid, playerRefComponent)`
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `removeFromStore()`
- **method** `void removePlayer(@Nonnull PlayerRef playerRef)`  
  _public_
- **method** `boolean removeWorld(@Nonnull String name)`  
  _public_
- **ctor** `removeWorldExceptionally(name)`
- **method** `void removeWorldExceptionally(@Nonnull String name)`  
  _public_
- **ctor** `replaceHolder(holder)`
- **ctor** `requireNonNull(name, "Name can't be null!")`
- **ctor** `requireNonNull(name, "Name can't be null!")`
- **method** `CompletableFuture<PlayerRef> resetPlayer(@Nonnull PlayerRef oldPlayer)`  
  _public_
- **method** `CompletableFuture<PlayerRef> resetPlayer(@Nonnull PlayerRef oldPlayer, @Nonnull Holder<EntityStore> holder)`  
  _public_
- **method** `CompletableFuture<PlayerRef> resetPlayer(@Nonnull PlayerRef playerRef, @Nonnull Holder<EntityStore> holder, @Nullable World world, @Nullable Transform transform)`  
  _public_
- **ctor** `resolve("blockIdMap.json")`
- **ctor** `resolve("blockIdMap.legacy.json")`
- **ctor** `resolve("worlds")`
- **ctor** `resolve(name)`
- **ctor** `resolve(name)`
- **ctor** `resolve(name)`
- **ctor** `resolve("World")`
- **method** `CompletableFuture<Void> runBackup()`  
  _public_
- **method** `new RuntimeException("Failed to create universe directory", e)`
- **method** `new RuntimeException("Failed to load Worlds", e)`
- **method** `void sendMessage(@Nonnull Message message)`  
  _public_
- **ctor** `sendMessage(message)`
- **ctor** `setChunkStorageProvider(provider)`
- **ctor** `setClientViewRadius(clientViewRadiusChunks)`
- **ctor** `setDefaultMaxChunksPerSecond(playerRefComponent)`
- **ctor** `setPlayerRef(playerRefComponent, playerComponent)`
- **ctor** `setPlayerRef(playerRef, newPlayer)`
- **method** `void setPlayerStorage(@Nonnull PlayerStorage playerStorage)`  
  _public_
- **ctor** `setQueuePackets(false)`
- **method** `void setup()`  
  _protected_
- **ctor** `setWorldGenProvider(provider)`
- **method** `void shutdown()`  
  _protected_
- **ctor** `shutdownAllWorlds()`
- **method** `void shutdownAllWorlds()`  
  _public_
- **ctor** `shutdownServer()`
- **ctor** `shutdownServer()`
- **ctor** `size()`
- **method** `void start()`  
  _protected_
- **ctor** `stop()`
- **ctor** `stopIndividualWorld()`
- **ctor** `stopIndividualWorld()`
- **ctor** `super(init)`
- **ctor** `thenAccept(v -> { /* */ oldPlayer.resetManagers(holder)`
- **ctor** `thenCompose(holder -> { /* */ ChunkTracker chunkTrackerComponent = new ChunkTracker()`
- **ctor** `toLowerCase()`
- **ctor** `toLowerCase()`
- **ctor** `toLowerCase()`
- **method** `MetricResults toMetricResults()`  
  _public_
- **ctor** `toMetricResults(this)`
- **ctor** `toString()`
- **method** `public Universe(@Nonnull JavaPluginInit init)`
- **ctor** `unmodifiableMap(this.worlds)`
- **method** `new UnsupportedOperationException()`
- **ctor** `validateDeleteOnRemove()`
- **ctor** `validateDeleteOnRemove()`
- **ctor** `valueOf(Options.WORLD_GEN_DIRECTORY)`
- **method** `new World(name, savePath, worldConfig)`
- **method** `new WorldLoadCancelledException()`
- **ctor** `write(packet)`
- **ctor** `write(packets)`
- **ctor** `writeNoCache(packet)`


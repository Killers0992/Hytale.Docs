# server/spawning/SpawningPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/SpawningPlugin.java`

## Types

### class `SpawningPlugin`

```java
public class SpawningPlugin extends JavaPlugin
```

#### Fields

- `Archetype<EntityStore> archetype`
- `WorldNPCSpawn> assetMap`
- `int beaconSetupCount`
- `BeaconNPCSpawn> beaconSpawnAssetMap`
- `BeaconSpawnManager beaconSpawnManager`  
  _final_
- `BeaconNPCSpawn> beaconSpawnMap`
- `BuilderInfo builder`
- `IntOpenHashSet changeSet`
- `IntOpenHashSet changeSet`
- `IntOpenHashSet changeSet`
- `IntOpenHashSet changeSet`
- `ChunkSpawnData> chunkSpawnDataComponentType`
- `ChunkSpawnedNPCData> chunkSpawnedNPCDataComponentType`
- `ChunkSuppressionEntry> chunkSuppressionEntryComponentType`
- `ChunkSuppressionQueue> chunkSuppressionQueueResourceType`
- `BuilderCodec<NPCSpawningConfig> CODEC`  
  _final_
- `Config<NPCSpawningConfig> config`  
  _final_
- `NPCSpawningConfig config`
- `int configIndex`
- `String DEFAULT_SPAWN_MARKER_MODEL`  
  _final_
- `String defaultMarkerModel`  
  _private_
- `EntityModule entityModule`
- `int environment`
- `EnvironmentSpawnParameters environment`
- `String environment`
- `Environment> environmentAssetMap`
- `WorldEnvironmentSpawnData environmentSpawnData`
- `String error`
- `String error`
- `String error`
- `String error`
- `ObjectArrayList<String> errors`
- `ObjectArrayList<String> errors`
- `ObjectArrayList<String> errors`
- `ObjectArrayList<String> errors`
- `return false`
- `return false`
- `FloodFillEntryPoolProviderSimple> floodFillEntryPoolProviderSimpleResourceType`
- `FloodFillPositionSelector> floodFillPositionSelectorComponentType`
- `int index`
- `int index`
- `int index`
- `int index`
- `int index`
- `InitialBeaconDelay> initialBeaconDelayComponentType`
- `return instance`
- `SpawningPlugin instance`  
  _static_
- `IntIterator<Integer> intIterator`
- `SpawnMarker>> iterator`
- `String key`
- `String key`
- `String key`
- `EntityStore>> legacyBeaconSpatialResource`
- `LegacySpawnBeaconEntity> legacySpawnBeaconComponentType`
- `SpawnMarker> loadedAssets`
- `BeaconNPCSpawn> loadedAssets`
- `Int2ObjectMap<BuilderInfo> loadedNPCs`
- `LocalSpawnBeacon> localSpawnBeaconComponentType`
- `LocalSpawnController> localSpawnControllerComponentType`
- `double localSpawnControllerJoinDelay`  
  _private_
- `double localSpawnControllerJoinDelay`  
  _private_
- `LocalSpawnState> localSpawnStateResourceType`
- `SpawnManager manager`
- `EntityStore>> manualSpawnBeaconSpatialResource`
- `SpawnMarker> marker`
- `int maxActiveJobs`  
  _private_
- `ModelAsset modelAsset`
- `ModelAsset modelAsset`
- `ModelAsset> modelAssetMap`
- `ModelAsset> modelMap`
- `Model.ModelReference modelReference`
- `Nameplate> nameplateComponentType`
- `String npc`
- `RoleSpawnParameters[] npcs`
- `IWeightedMap<SpawnMarker.SpawnConfiguration> npcs`
- `WorldNPCSpawnStat npcSpawnData`
- `WorldNPCSpawn> npcWorldSpawnMap`
- `ObjectIterator<BuilderInfo> objectIterator`
- `ObjectListIterator<String> objectListIterator`
- `ObjectListIterator<String> objectListIterator`
- `ObjectListIterator<String> objectListIterator`
- `ObjectListIterator<String> objectListIterator`
- `int OVERPOPULATION_GROUP_BUFFER`  
  _final_
- `float OVERPOPULATION_RATIO`  
  _final_
- `PersistentModel> persistentModelComponentType`
- `Player> playerComponentType`
- `EntityStore>> playerSpatialComponent`
- `Query<EntityStore> query`  
  _final_
- `Set<String> removedAssets`
- `Set<String> removedAssets`
- `int setupCount`
- `BeaconNPCSpawn spawn`
- `SpawnBeacon> spawnBeaconComponentType`
- `SpawnBeaconReference> spawnBeaconReferenceComponentType`
- `double spawnBudgetFactor`  
  _private_
- `SpawnJobData> spawnJobDataComponentType`
- `SpawnMarkerBlockReference> spawnMarkerBlockReferenceComponentType`
- `SpawnMarkerBlockState> spawnMarkerBlockStateComponentType`
- `SpawnMarkerEntity> spawnMarkerComponentType`
- `Model spawnMarkerModel`  
  _private_
- `String spawnMarkerModelId`
- `SpawnMarkerReference> spawnMarkerReferenceComponentType`
- `EntityStore>> spawnMarkerSpatialResource`
- `SpawnSuppressionController> spawnSuppressionControllerResourceType`
- `BsonDocument spawnSuppressor`
- `SpawnSuppressionComponent> spawnSuppressorComponentType`
- `long start`
- `int TICK_COLUMN_BUDGET`  
  _final_
- `int tickColumnBudget`  
  _private_
- `TransformComponent> transformComponentType`
- `return true`
- `BsonDocument> unknownComponents`
- `UnknownComponents<EntityStore>> unknownComponentsComponentType`
- `UUIDComponent> uuidComponentType`
- `WorldNPCSpawn value`
- `BeaconNPCSpawn value`
- `World world`
- `int worldSetupCount`
- `WorldSpawnData worldSpawnData`
- `WorldSpawnData> worldSpawnDataResourceType`
- `WorldSpawnManager worldSpawnManager`  
  _final_
- `SpawnWrapper wrapper`

#### Methods / Constructors

- **ctor** `add(index)`
- **ctor** `add(index)`
- **ctor** `add(index)`
- **ctor** `add(index)`
- **method** `new BeaconSpawnManager()`
- **ctor** `build()`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `createUnitScaleModel(modelAsset)`
- **ctor** `createUnitScaleModel(modelAsset)`
- **ctor** `firstSet()`
- **ctor** `floor(config.spawnBudgetFactor * 20480.0D)`
- **ctor** `for(RoleSpawnParameters npc : npcs)`
- **ctor** `for(ObjectListIterator<String> objectListIterator = errors.iterator()`
- **ctor** `for(ObjectListIterator<String> objectListIterator = errors.iterator()`
- **ctor** `for(ObjectListIterator<String> objectListIterator = errors.iterator()`
- **ctor** `for(IntIterator<Integer> intIterator = changeSet.iterator()`
- **ctor** `for(ObjectListIterator<String> objectListIterator = errors.iterator()`
- **ctor** `forEach(config -> { /* */ try { /* */ String npc = config.getNpc()`
- **method** `SpawningPlugin get()`  
  _static_
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `getArchetype()`
- **ctor** `getAsset(spawnMarkerModelId)`
- **ctor** `getAsset("NPC_Spawn_Marker")`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetOrDefault(configIndex, null)`
- **ctor** `getBeaconSpawns(environmentIndex)`
- **method** `List<BeaconSpawnWrapper> getBeaconSpawnsForEnvironment(int environmentIndex)`  
  _public_
- **method** `BeaconSpawnWrapper getBeaconSpawnWrapper(int configId)`  
  _public_
- **method** `ChunkSpawnData> getChunkSpawnDataComponentType()`
- **method** `ChunkSpawnedNPCData> getChunkSpawnedNPCDataComponentType()`
- **method** `ChunkSuppressionEntry> getChunkSuppressionEntryComponentType()`
- **method** `ChunkSuppressionQueue> getChunkSuppressionQueueResourceType()`
- **ctor** `getComponentType(LegacySpawnBeaconEntity.class)`
- **ctor** `getComponentType(SpawnBeacon.class)`
- **ctor** `getComponentType(SpawnMarkerBlockState.class)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEnvironment()`
- **method** `double getEnvironmentDensity(int environmentIndex)`  
  _public_
- **ctor** `getEnvironmentSpawnParameters(environmentIndex)`
- **method** `FloodFillEntryPoolProviderSimple> getFloodFillEntryPoolProviderSimpleResourceType()`
- **method** `FloodFillPositionSelector> getFloodFillPositionSelectorComponentType()`
- **ctor** `getIndex(environment)`
- **ctor** `getIndex(config)`
- **ctor** `getIndex(config)`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(key)`
- **method** `InitialBeaconDelay> getInitialBeaconDelayComponentType()`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **ctor** `getKeyName()`
- **ctor** `getLoadedAssets()`
- **ctor** `getLoadedAssets()`
- **ctor** `getLoadedAssets()`
- **ctor** `getLoadedNPCs()`
- **method** `LocalSpawnBeacon> getLocalSpawnBeaconComponentType()`
- **method** `LocalSpawnController> getLocalSpawnControllerComponentType()`
- **method** `double getLocalSpawnControllerJoinDelay()`  
  _public_
- **method** `LocalSpawnState> getLocalSpawnStateResourceType()`
- **method** `EntityStore>> getManualSpawnBeaconSpatialResource()`
- **method** `int getMaxActiveJobs()`  
  _public_
- **ctor** `getNPCs()`
- **ctor** `getPlayerComponentType()`
- **ctor** `getPlayerSpatialResourceType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRemovedAssets()`
- **ctor** `getRemovedAssets()`
- **method** `IntSet getRolesForEnvironment(int environment)`  
  _public_
- **ctor** `getRolesForEnvironment(environment)`
- **method** `SpawnBeaconReference> getSpawnBeaconReferenceComponentType()`
- **method** `SpawnJobData> getSpawnJobDataComponentType()`
- **method** `SpawnMarkerBlockReference> getSpawnMarkerBlockReferenceComponentType()`
- **method** `SpawnMarkerEntity> getSpawnMarkerComponentType()`
- **method** `Model getSpawnMarkerModel()`  
  _public_
- **method** `SpawnMarkerReference> getSpawnMarkerReferenceComponentType()`
- **method** `EntityStore>> getSpawnMarkerSpatialResource()`
- **method** `SpawnSuppressionController> getSpawnSuppressionControllerResourceType()`
- **method** `SpawnSuppressionComponent> getSpawnSuppressorComponentType()`
- **ctor** `getSpawnWrapper(configId)`
- **ctor** `getSpawnWrapper(configuration)`
- **method** `int getTickColumnBudget()`  
  _public_
- **ctor** `getTransformComponentType()`
- **ctor** `getUnknownComponents()`
- **ctor** `getUnknownComponentType()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getWeightedConfigurations()`
- **ctor** `getWorld()`
- **ctor** `getWorldEnvironmentSpawnData(environment)`
- **method** `EnvironmentSpawnParameters getWorldEnvironmentSpawnParameters(int environmentIndex)`  
  _public_
- **ctor** `getWorldEnvironmentSpawnParameters(environmentIndex)`
- **method** `WorldSpawnData> getWorldSpawnDataResourceType()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(modelAsset == null)`
- **ctor** `if(modelAsset == null)`
- **ctor** `if(!beaconSpawn)`
- **ctor** `if(environment != Integer.MIN_VALUE)`
- **ctor** `if(environmentSpawnData != null)`
- **ctor** `if(npc != null)`
- **method** `new IllegalArgumentException("Unknown key! " + environment)`
- **method** `new IllegalArgumentException("Unknown key! " + config)`
- **method** `new IllegalArgumentException("Unknown key! " + config)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IntOpenHashSet()`
- **method** `new IntOpenHashSet()`
- **method** `new IntOpenHashSet()`
- **method** `new IntOpenHashSet()`
- **ctor** `intValue()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `log("Spawn marker model %s does not exist")`
- **ctor** `log(error)`
- **ctor** `log(error)`
- **ctor** `log(error)`
- **ctor** `log("Successfully set up %s world spawn configurations", worldSetupCount)`
- **ctor** `log("Successfully set up %s beacon spawn configurations", beaconSetupCount)`
- **ctor** `log("Successfully rebuilt %s beacon spawn configurations", setupCount)`
- **ctor** `log("Validating Spawn assets phase...")`
- **ctor** `log(error)`
- **ctor** `nanoTime()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `void onBeaconNPCSpawnsLoaded(@Nonnull LoadedAssetsEvent<String, BeaconNPCSpawn, IndexedLookupTableAssetMap<String, BeaconNPCSpawn>> event)`  
  _private_
- **method** `void onBeaconNPCSpawnsRemoved(@Nonnull RemovedAssetsEvent<String, BeaconNPCSpawn, IndexedLookupTableAssetMap<String, BeaconNPCSpawn>> event)`  
  _private_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEnvironmentChange(@Nonnull LoadedAssetsEvent<String, Environment, IndexedLookupTableAssetMap<String, Environment>> event)`  
  _private_
- **ctor** `onEnvironmentChanged()`
- **ctor** `onEnvironmentChanged()`
- **method** `void onLoadAsset(@Nonnull LoadAssetEvent event)`  
  _private_
- **method** `void onLoadedNPCEvent(@Nonnull AllNPCsLoadedEvent loadedNPCEvent)`  
  _private_
- **method** `void onModelAssetChange(@Nonnull LoadedAssetsEvent<String, ModelAsset, DefaultAssetMap<String, ModelAsset>> event)`  
  _private_
- **ctor** `onNPCSpawnRemoved(removed)`
- **ctor** `onNPCSpawnRemoved(removed)`
- **method** `void onSpawnMarkersChange(@Nonnull LoadedAssetsEvent<String, SpawnMarker, DefaultAssetMap<String, SpawnMarker>> event)`  
  _protected_
- **method** `void onSpawnMarkersRemove(@Nonnull RemovedAssetsEvent<String, SpawnMarker, DefaultAssetMap<String, SpawnMarker>> event)`  
  _static_
- **method** `void onWorldNPCSpawnsLoaded(@Nonnull LoadedAssetsEvent<String, WorldNPCSpawn, IndexedLookupTableAssetMap<String, WorldNPCSpawn>> event)`  
  _private_
- **method** `void onWorldNPCSpawnsRemoved(@Nonnull RemovedAssetsEvent<String, WorldNPCSpawn, IndexedLookupTableAssetMap<String, WorldNPCSpawn>> event)`  
  _private_
- **method** `void rebuildBeaconSpawnConfigurations(@Nullable IntSet changeSet)`  
  _private_
- **ctor** `register(LoadedAssetsEvent.class, Environment.class, this::onEnvironmentChange)`
- **ctor** `register(AllNPCsLoadedEvent.class, this::onLoadedNPCEvent)`
- **ctor** `register(LoadedAssetsEvent.class, SpawnMarker.class, this::onSpawnMarkersChange)`
- **ctor** `register(RemovedAssetsEvent.class, SpawnMarker.class, SpawningPlugin::onSpawnMarkersRemove)`
- **ctor** `register(LoadedAssetsEvent.class, WorldNPCSpawn.class, this::onWorldNPCSpawnsLoaded)`
- **ctor** `register(LoadedAssetsEvent.class, BeaconNPCSpawn.class, this::onBeaconNPCSpawnsLoaded)`
- **ctor** `register(RemovedAssetsEvent.class, WorldNPCSpawn.class, this::onWorldNPCSpawnsRemoved)`
- **ctor** `register(RemovedAssetsEvent.class, BeaconNPCSpawn.class, this::onBeaconNPCSpawnsRemoved)`
- **ctor** `register(LoadedAssetsEvent.class, ModelAsset.class, this::onModelAssetChange)`
- **ctor** `register("TriggerSpawnMarkers", TriggerSpawnMarkersInteraction.class, TriggerSpawnMarkersInteraction.CODEC)`
- **ctor** `registerComponent(SpawnMarkerEntity.class, "SpawnMarkerComponent", SpawnMarkerEntity.CODEC)`
- **ctor** `registerComponent(LocalSpawnController.class, LocalSpawnController::new)`
- **ctor** `registerComponent(LocalSpawnBeacon.class, "LocalSpawnBeacon", LocalSpawnBeacon.CODEC)`
- **ctor** `registerComponent(SpawnSuppressionComponent.class, "SpawnSuppression", SpawnSuppressionComponent.CODEC)`
- **ctor** `registerComponent(InitialBeaconDelay.class, InitialBeaconDelay::new)`
- **ctor** `registerComponent(SpawnMarkerReference.class, "SpawnMarkerReference", SpawnMarkerReference.CODEC)`
- **ctor** `registerComponent(SpawnBeaconReference.class, "SpawnBeaconReference", SpawnBeaconReference.CODEC)`
- **ctor** `registerComponent(SpawnMarkerBlockReference.class, "SpawnMarkerBlockReference", SpawnMarkerBlockReference.CODEC)`
- **ctor** `registerComponent(SpawnJobData.class, SpawnJobData::new)`
- **ctor** `registerComponent(ChunkSpawnData.class, ChunkSpawnData::new)`
- **ctor** `registerComponent(ChunkSpawnedNPCData.class, "ChunkSpawnedNPCData", ChunkSpawnedNPCData.CODEC)`
- **ctor** `registerCoreComponentType("TriggerSpawnBeacon", com.hypixel.hytale.server.spawning.corecomponents.builders.BuilderActionTriggerSpawnBeacon::new)`
- **ctor** `registerResource(WorldSpawnData.class, WorldSpawnData::new)`
- **ctor** `registerResource(LocalSpawnState.class, LocalSpawnState::new)`
- **ctor** `registerResource(SpawnSuppressionController.class, "SpawnSuppressionController", SpawnSuppressionController.CODEC)`
- **ctor** `registerResource(FloodFillEntryPoolProviderSimple.class, FloodFillEntryPoolProviderSimple::new)`
- **ctor** `registerResource(ChunkSuppressionQueue.class, ChunkSuppressionQueue::new)`
- **ctor** `remove("SpawnSuppressor")`
- **ctor** `removeSpawnWrapper(configIndex)`
- **method** `void setup()`  
  _public_
- **ctor** `setUpWithAllRoles()`
- **method** `void setUpWithAllRoles()`  
  _private_
- **ctor** `shouldDespawn(world, timeManager)`
- **method** `boolean shouldNPCDespawn(@Nonnull Store<EntityStore> store, @Nonnull NPCEntity npcComponent, @Nonnull WorldTimeResource timeManager, int configuration, boolean beaconSpawn)`  
  _public_
- **method** `void shutdown()`  
  _public_
- **method** `public SpawningPlugin(@Nonnull JavaPluginInit init)`
- **method** `void start()`  
  _public_
- **ctor** `super(init)`
- **method** `new UnsupportedOperationException("Not implemented")`
- **method** `new UnsupportedOperationException("Not implemented")`
- **ctor** `validateSpawnableRole(npc)`
- **method** `void validateSpawnMarkers(@Nonnull Map<String, SpawnMarker> markers, @Nonnull List<String> errors)`  
  _static_
- **method** `void validateSpawnsConfigurations(String type, @Nonnull Map<String, T> spawns, @Nonnull List<String> errors)`
- **ctor** `withConfig("SpawningModule", NPCSpawningConfig.CODEC)`
- **method** `new WorldSpawnManager()`

### class `LegacySpawnSuppressorEntityMigration`

```java
static class LegacySpawnSuppressorEntityMigration extends EntityModule.MigrationSystem /* */
```

#### Fields

- `Archetype<EntityStore> archetype`
- `Model.ModelReference modelReference`
- `Nameplate> nameplateComponentType`
- `PersistentModel> persistentModelComponentType`
- `Query<EntityStore> query`  
  _final_
- `BsonDocument spawnSuppressor`
- `BsonDocument> unknownComponents`
- `UnknownComponents<EntityStore>> unknownComponentsComponentType`
- `UUIDComponent> uuidComponentType`

#### Methods / Constructors

- **ctor** `firstSet()`
- **ctor** `get()`
- **ctor** `getArchetype()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getUnknownComponents()`
- **ctor** `getUnknownComponentType()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `remove("SpawnSuppressor")`

### class `NPCSpawningConfig`

```java
static class NPCSpawningConfig
```

#### Fields

- `BuilderCodec<NPCSpawningConfig> CODEC`  
  _final_
- `String defaultMarkerModel`  
  _private_
- `double localSpawnControllerJoinDelay`  
  _private_
- `int maxActiveJobs`  
  _private_
- `double spawnBudgetFactor`  
  _private_

#### Methods / Constructors

- **ctor** `build()`


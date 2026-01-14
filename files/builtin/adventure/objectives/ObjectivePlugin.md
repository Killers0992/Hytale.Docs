# builtin/adventure/objectives/ObjectivePlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/ObjectivePlugin.java`

## Types

### class `ObjectivePlugin`

```java
public class ObjectivePlugin extends JavaPlugin
```

#### Fields

- `HashSet<UUID> activeObjectiveUUIDs`
- `Set<UUID> activeObjectiveUUIDs`
- `Set<UUID> activeObjectiveUUIDs`
- `HashSet<UUID> activeObjectiveUUIDs`
- `HashSet<UUID> activeObjectiveUUIDs`
- `Set<UUID> activeObjectiveUUIDs`
- `Set<UUID> activeObjectiveUUIDs`
- `ObjectiveAsset asset`
- `Message assetTitleMessage`
- `BuilderCodec<ObjectivePluginConfig> CODEC`  
  _final_
- `ObjectiveHistoryData completedObjectiveData`
- `ObjectiveHistoryData> completedObjectiveDataMap`
- `ObjectiveLineHistoryData completedObjectiveLineData`
- `ObjectiveLineHistoryData> completedObjectiveLineDataMap`
- `ObjectiveCompletion>> completionGenerators`
- `Config<ObjectivePluginConfig> config`  
  _final_
- `ObjectiveTask[] currentTasks`
- `ObjectiveTask[] currentTasks`
- `DataStoreProvider dataStoreProvider`  
  _private_
- `LivingEntity entity`
- `EntityModule entityModule`
- `ObjectiveLineHistoryData> entry`
- `return false`
- `return false`
- `short i`
- `return instance`
- `ObjectivePlugin instance`  
  _static_
- `CombinedItemContainer inventory`
- `Set<UUID> inventoryItemObjectiveUUIDs`
- `ItemStack itemStack`
- `Iterator<UUID> iterator`
- `ObjectiveLineHistoryData>> iterator`
- `ObjectiveLineAsset>> iterator`
- `ObjectiveLocationMarkerAsset> loadedAssets`
- `ModelAsset modelAsset`
- `ModelAsset modelAsset`
- `ModelAsset> modelMap`
- `Objective newObjective`
- `String nextObjectiveId`
- `String[] nextObjectiveLineIds`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `Objective objective`
- `return objective`
- `return objective`
- `Objective objective`
- `Objective objective`
- `return objective`
- `Objective objective`
- `Objective objective`
- `Objective objective`
- `Objective objective`
- `Objective objective`
- `Objective objective`
- `String OBJECTIVE_LOCATION_MARKER_MODEL_ID`  
  _final_
- `ObjectiveAsset objectiveAsset`
- `String objectiveAssetId`
- `ObjectiveDataStore objectiveDataStore`  
  _private_
- `ObjectiveDataStore objectiveDataStore`
- `ObjectiveHistoryComponent objectiveHistoryComponent`
- `ObjectiveHistoryComponent objectiveHistoryComponent`
- `ObjectiveHistoryComponent> objectiveHistoryComponentType`
- `String objectiveId`
- `String[] objectiveIds`
- `String[] objectiveIds`
- `ObjectiveLineAsset objectiveLineAsset`
- `ObjectiveLineAsset objectiveLineAsset`
- `ObjectiveLineAsset> objectiveLineEntry`
- `ObjectiveLineHistoryData objectiveLineHistoryData`
- `ObjectiveLineHistoryData objectiveLineHistoryData`
- `ObjectiveLineHistoryData objectiveLineHistoryData`
- `ObjectiveLineHistoryData> objectiveLineHistoryPerPlayerMap`
- `String objectiveLineId`
- `String objectiveLineId`
- `Message objectiveLineIdMessage`
- `ObjectiveLocationMarker> objectiveLocationMarkerComponentType`
- `Model objectiveLocationMarkerModel`  
  _private_
- `UUID objectiveUUID`
- `UUID objectiveUUID`
- `UUID objectiveUUID`
- `World objectiveWorld`
- `Player player`
- `Player player`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerConfigData playerConfigData`
- `HashSet<UUID> playerList`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef> playerRefComponentType`
- `Ref<EntityStore> playerReference`
- `Ref<EntityStore> playerReference`
- `Ref<EntityStore> playerReference`
- `Ref<EntityStore> playerReference`
- `EntityStore>> playerSpatialComponent`
- `UUID playerUUID`
- `UUID playerUUID`
- `UUID playerUUID`
- `AndQuery<EntityStore> query`
- `ReachLocationMarker> reachLocationMarkerComponentType`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> reference`
- `long SAVE_INTERVAL_MINUTES`  
  _final_
- `StringBuilder sb`
- `boolean setupResult`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `ObjectiveTask>> taskGenerators`
- `TrackOrUpdateObjective trackObjectivePacket`
- `return true`
- `return true`
- `return true`
- `return true`
- `Universe universe`
- `Universe universe`
- `Universe universe`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `World world`
- `World world`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `add(playerUUID)`
- **ctor** `add(objectiveUUID)`
- **ctor** `add(objectiveUUID)`
- **ctor** `addActivePlayerUUID(playerUUID)`
- **method** `void addPlayerToExistingObjective(@Nonnull Store<EntityStore> store, @Nonnull UUID playerUUID, @Nonnull UUID objectiveUUID)`  
  _public_
- **ctor** `append("\n\n")`
- **ctor** `apply(completionAsset)`
- **ctor** `build()`
- **ctor** `cancel()`
- **method** `void cancelObjective(@Nonnull UUID objectiveUUID, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean canPlayerDoObjective(@Nonnull Player player, @Nonnull String objectiveAssetId)`  
  _public_
- **method** `boolean canPlayerDoObjectiveLine(@Nonnull Player player, @Nonnull String objectiveLineId)`  
  _public_
- **ctor** `checkTaskSetCompletion(store)`
- **ctor** `checkTaskSetCompletion(store)`
- **ctor** `cloneForPlayers(playerUUIDs)`
- **method** `ObjectiveCompletion createCompletion(@Nonnull ObjectiveCompletionAsset completionAsset)`  
  _public_
- **method** `ObjectiveTask createTask(@Nonnull ObjectiveTaskAsset task, int taskSetIndex, int taskIndex)`  
  _public_
- **ctor** `createUnitScaleModel(modelAsset)`
- **ctor** `createUnitScaleModel(modelAsset)`
- **method** `new DiskDataStoreProvider("objectives")`
- **ctor** `for(UUID objectiveUUID : activeObjectiveUUIDs)`
- **ctor** `for(UUID playerUUID : playerUUIDs)`
- **ctor** `for(UUID objectiveUUID : activeObjectiveUUIDs)`
- **ctor** `for(String nextObjectiveLineId : nextObjectiveLineIds)`
- **ctor** `for(ObjectiveTask task : currentTasks)`
- **ctor** `for(ObjectiveTask task : currentTasks)`
- **ctor** `for(UUID objectiveUUID : activeObjectiveUUIDs)`
- **ctor** `for(i = 0; i < inventory.getCapacity()`
- **ctor** `for(UUID activeObjectiveUUID : activeObjectiveUUIDs)`
- **method** `ObjectivePlugin get()`  
  _static_
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get(objectiveId)`
- **ctor** `get()`
- **ctor** `get(objectiveLineId)`
- **ctor** `get("Objective_Location_Marker")`
- **ctor** `getActiveObjectiveUUIDs()`
- **ctor** `getActiveObjectiveUUIDs()`
- **ctor** `getActiveObjectiveUUIDs()`
- **ctor** `getActiveObjectiveUUIDs()`
- **ctor** `getAsset("Objective_Location_Marker")`
- **ctor** `getAsset(objectiveId)`
- **ctor** `getAsset(objectiveLineId)`
- **ctor** `getCombinedHotbarFirst()`
- **ctor** `getComponent(playerReference, this.objectiveHistoryComponentType)`
- **ctor** `getComponent(playerReference, this.objectiveHistoryComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getCurrentTasks()`
- **ctor** `getCurrentTasks()`
- **method** `DataStoreProvider getDataStoreProvider()`  
  _public_
- **ctor** `getEntity()`
- **ctor** `getFromMetadataOrNull(StartObjectiveInteraction.OBJECTIVE_UUID)`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getItemStack(i)`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **ctor** `getLoadedAssets()`
- **ctor** `getLoadedAssets()`
- **ctor** `getNextObjectiveLineIds()`
- **ctor** `getObjective(objectiveUUID)`
- **ctor** `getObjective(objectiveUUID)`
- **ctor** `getObjective(objectiveUUID)`
- **ctor** `getObjective(activeObjectiveUUID)`
- **ctor** `getObjectiveAsset()`
- **method** `String getObjectiveDataDump()`  
  _public_
- **method** `ObjectiveDataStore getObjectiveDataStore()`  
  _public_
- **ctor** `getObjectiveDataStore()`
- **method** `ObjectiveHistoryComponent> getObjectiveHistoryComponentType()`
- **ctor** `getObjectiveHistoryMap()`
- **ctor** `getObjectiveId()`
- **ctor** `getObjectiveIds()`
- **ctor** `getObjectiveIds()`
- **ctor** `getObjectiveLineAsset()`
- **ctor** `getObjectiveLineHistoryData()`
- **ctor** `getObjectiveLineHistoryData()`
- **ctor** `getObjectiveLineHistoryData()`
- **ctor** `getObjectiveLineHistoryMap()`
- **method** `ObjectiveLocationMarker> getObjectiveLocationMarkerComponentType()`
- **method** `Model getObjectiveLocationMarkerModel()`  
  _public_
- **ctor** `getObjectiveUUID()`
- **ctor** `getObjectiveUUID()`
- **ctor** `getPlayer(playerUUID)`
- **ctor** `getPlayer(playerUUID)`
- **ctor** `getPlayer(playerUUID)`
- **ctor** `getPlayer(playerUUID)`
- **ctor** `getPlayer(playerUUID)`
- **ctor** `getPlayerConfigData()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerSpatialResourceType()`
- **method** `ReachLocationMarker> getReachLocationMarkerComponentType()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld(activeObjective.worldUUID)`
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(modelAsset == null)`
- **ctor** `if(asset == null)`
- **ctor** `if(playerRefComponent != null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(objectiveLineAsset == null)`
- **ctor** `if(nextObjectiveId == null)`
- **ctor** `if(completedObjectiveData != null)`
- **ctor** `if(completedObjectiveLineData != null)`
- **ctor** `if(playerRef == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(activeObjectiveUUIDs == null)`
- **ctor** `if(objective == null)`
- **ctor** `if(objectiveWorld != null)`
- **ctor** `if(entity instanceof Player)`
- **ctor** `if(objectiveUUID != null)`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `loadObjective(objectiveUUID, store)`
- **ctor** `loadObjective(objectiveUUID, store)`
- **ctor** `loadObjective(objectiveUUID, store)`
- **ctor** `log("Failed to find objective asset '%s'", objectiveId)`
- **ctor** `markDirty()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `new Objective(asset, objectiveUUID, playerUUIDs, worldUUID, markerUUID)`
- **method** `void objectiveCompleted(@Nonnull Objective objective, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public ObjectivePlugin(@Nonnull JavaPluginInit init)`
- **method** `void onLivingEntityInventoryChange(@Nonnull LivingEntityInventoryChangeEvent event)`  
  _private_
- **method** `void onModelAssetChange(@Nonnull LoadedAssetsEvent<String, ModelAsset, DefaultAssetMap<String, ModelAsset>> event)`  
  _private_
- **method** `void onObjectiveAssetLoaded(@Nonnull LoadedAssetsEvent<String, ObjectiveAsset, DefaultAssetMap<String, ObjectiveAsset>> event)`  
  _private_
- **method** `void onObjectiveLineAssetLoaded(@Nonnull LoadedAssetsEvent<String, ObjectiveLineAsset, DefaultAssetMap<String, ObjectiveLineAsset>> event)`  
  _private_
- **method** `void onObjectiveLocationMarkerChange(@Nonnull LoadedAssetsEvent<String, ObjectiveLocationMarkerAsset, DefaultAssetMap<String, ObjectiveLocationMarkerAsset>> event)`  
  _static_
- **method** `void onPlayerDisconnect(@Nonnull PlayerDisconnectEvent event)`  
  _private_
- **method** `void onWorldAdded(AddWorldEvent event)`  
  _private_
- **ctor** `put(assetClass, generator)`
- **ctor** `put(assetClass, generator)`
- **ctor** `register(LoadedAssetsEvent.class, ObjectiveLineAsset.class, this::onObjectiveLineAssetLoaded)`
- **ctor** `register(LoadedAssetsEvent.class, ObjectiveAsset.class, this::onObjectiveAssetLoaded)`
- **ctor** `register(PlayerDisconnectEvent.class, this::onPlayerDisconnect)`
- **ctor** `register(LoadedAssetsEvent.class, ObjectiveLocationMarkerAsset.class, ObjectivePlugin::onObjectiveLocationMarkerChange)`
- **ctor** `register(LoadedAssetsEvent.class, ModelAsset.class, this::onModelAssetChange)`
- **ctor** `register("StartObjective", StartObjectiveInteraction.class, StartObjectiveInteraction.CODEC)`
- **ctor** `register("CanBreakRespawnPoint", CanBreakRespawnPointInteraction.class, CanBreakRespawnPointInteraction.CODEC)`
- **ctor** `register(id, assetClass, assetCodec)`
- **ctor** `register(id, implementationClass, implementationCodec)`
- **ctor** `register(id, assetClass, codec)`
- **method** `void registerCompletion(String id, Class<T> assetClass, Codec<T> codec, Function<T, U> generator)`
- **ctor** `registerComponent(ReachLocationMarker.class, "ReachLocationMarker", ReachLocationMarker.CODEC)`
- **ctor** `registerComponent(ObjectiveLocationMarker.class, "ObjectiveLocation", ObjectiveLocationMarker.CODEC)`
- **ctor** `registerComponent(ObjectiveHistoryComponent.class, "ObjectiveHistory", ObjectiveHistoryComponent.CODEC)`
- **ctor** `registerGlobal(LivingEntityInventoryChangeEvent.class, this::onLivingEntityInventoryChange)`
- **ctor** `registerGlobal(AddWorldEvent.class, this::onWorldAdded)`
- **method** `void registerTask(String id, Class<T> assetClass, Codec<T> assetCodec, Class<U> implementationClass, Codec<U> implementationCodec, TriFunction<T, Integer, Integer, U> generator)`
- **ctor** `registerTaskRef(implementationClass)`
- **ctor** `remove(objectiveUUID)`
- **ctor** `removeActivePlayerUUID(playerUUID)`
- **ctor** `removeActivePlayerUUID(playerUUID)`
- **ctor** `removeObjective(objectiveUUID)`
- **ctor** `removeObjective(objectiveUUID)`
- **method** `void removePlayerFromExistingObjective(@Nonnull Store<EntityStore> store, @Nonnull UUID playerUUID, @Nonnull UUID objectiveUUID)`  
  _public_
- **ctor** `saveToDiskAllObjectives()`
- **ctor** `setActiveObjectiveUUIDs(activeObjectiveUUIDs)`
- **ctor** `setActiveObjectiveUUIDs(activeObjectiveUUIDs)`
- **ctor** `setActiveObjectiveUUIDs(activeObjectiveUUIDs)`
- **ctor** `setObjectiveLineHistoryData(objectiveLineHistoryData)`
- **method** `void setup()`  
  _protected_
- **ctor** `setup(store)`
- **method** `void shutdown()`  
  _protected_
- **method** `void start()`  
  _protected_
- **method** `Objective startObjective(@Nonnull String objectiveId, @Nonnull Set<UUID> playerUUIDs, @Nonnull UUID worldUUID, @Nullable UUID markerUUID, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `Objective startObjective(@Nonnull String objectiveId, @Nullable UUID objectiveUUID, @Nonnull Set<UUID> playerUUIDs, @Nonnull UUID worldUUID, @Nullable UUID markerUUID, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `Objective startObjectiveLine(@Nonnull Store<EntityStore> store, @Nonnull String objectiveLineId, @Nonnull Set<UUID> playerUUIDs, @Nonnull UUID worldUUID, @Nullable UUID markerUUID)`  
  _public_
- **ctor** `storeObjectiveHistoryData(objective)`
- **method** `void storeObjectiveHistoryData(@Nonnull Objective objective)`  
  _public_
- **method** `void storeObjectiveLineHistoryData(@Nonnull ObjectiveLineHistoryData objectiveLineHistoryData, @Nonnull Set<UUID> playerUUIDs)`  
  _public_
- **method** `new StringBuilder("Objective Data\n")`
- **ctor** `super(init)`
- **ctor** `toString()`
- **ctor** `translation(objectiveLineId)`
- **ctor** `unloadObjective(objectiveUUID)`
- **ctor** `unloadObjective(objectiveUUID)`
- **ctor** `untrackObjectiveForPlayer(objective, playerUUID)`
- **ctor** `untrackObjectiveForPlayer(objective, playerUUID)`
- **method** `void untrackObjectiveForPlayer(@Nonnull Objective objective, @Nonnull UUID playerUUID)`  
  _public_
- **ctor** `untrackObjectiveForPlayer(objective, playerUUID)`
- **ctor** `withConfig(ObjectivePluginConfig.CODEC)`

### class `ObjectivePluginConfig`

```java
static class ObjectivePluginConfig
```

#### Fields

- `BuilderCodec<ObjectivePluginConfig> CODEC`  
  _final_
- `DataStoreProvider dataStoreProvider`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new DiskDataStoreProvider("objectives")`
- **method** `DataStoreProvider getDataStoreProvider()`  
  _public_


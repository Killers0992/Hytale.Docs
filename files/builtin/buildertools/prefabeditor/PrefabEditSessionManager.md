# builtin/buildertools/prefabeditor/PrefabEditSessionManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/PrefabEditSessionManager.java`

## Types

### class `PrefabEditSessionManager`

```java
public class PrefabEditSessionManager
```

#### Fields

- `PrefabEditSession> activeEditSessions`
- `FlatWorldGenProvider.Layer airLayer`
- `String[] bestWeatherId`
- `FlatWorldGenProvider.Layer bottomLayer`
- `return buffer`
- `HashSet<UUID> cancelledLoading`  
  _final_
- `WorldConfig config`
- `int currentGroup`
- `String DEFAULT_CHUNK_ENVIRONMENT`  
  _final_
- `String DEFAULT_ENVIRONMENT`  
  _final_
- `String DEFAULT_GRASS_TINT_HEX`  
  _final_
- `String DEFAULT_NEW_WORLD_ZERO_COORDINATE_BLOCK_NAME`  
  _final_
- `Color DEFAULT_TINT`  
  _final_
- `short emptySlot`
- `boolean enableTicking`
- `Environment environment`
- `String environment`
- `EventRegistry eventRegistry`
- `Transform finalReturnLocation`
- `World finalReturnWorld`
- `IWeightedMap<WeatherForecast> forecast`
- `CompletableFuture<World> future`
- `Integer group`
- `int heightOfTallestPrefab`
- `double[] highestWeight`
- `ItemContainer hotbar`
- `int hotbarSize`
- `< hotbarSize`
- `< hotbarSize`
- `int i`
- `int i`
- `CompletableFuture[] initializationFutures`
- `HashSet<UUID> inProgressLoading`  
  _final_
- `UUID> inProgressTeleportations`
- `Inventory inventory`
- `ItemStack itemStack`
- `ItemStack itemStack`
- `PrefabLoadingState loadingState`
- `PrefabLoadingState loadingState`
- `HytaleLogger LOGGER`  
  _final_
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_SOMETHING_WENT_WRONG`  
  _final_
- `Message MESSAGE_COMMANDS_PREFAB_EDIT_SESSION_MANAGER_EXISTING_EDIT_SESSION`  
  _final_
- `MovementStates movementStates`
- `MovementStatesComponent movementStatesComponent`
- `int nextGroup`
- `float NOON_TIME`  
  _final_
- `long now`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `ObjectArrayList<IPrefabBuffer> objectArrayList`
- `Path parentDir`
- `Integer> parentDirToGroup`
- `Color parsed`
- `Path pathForCallback`
- `PrefabLoadingState.Phase phase`
- `Player playerComponent`
- `Holder<EntityStore> playerHolder`
- `Ref<EntityStore> playerRef`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `UUID playerUuid`
- `UUID playerUUID`
- `UUID playerUUID`
- `String PREFAB_EDITING_WORLD_NAME_PREFIX`  
  _final_
- `String PREFAB_SELECTOR_TOOL_ID`  
  _final_
- `IPrefabBuffer prefabAccessor`
- `< prefabCount`
- `PrefabEditorCreationContext prefabEditorCreationContext`
- `PrefabEditorCreationContext prefabEditorCreationContext`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSession prefabEditSession`
- `int prefabHeight`
- `int prefabIndex`
- `CompletableFuture<IPrefabBuffer> prefabLoadingFuture`
- `PrefabLoadingState prefabLoadingState`
- `Path prefabPath`
- `Path prefabPath`
- `Path prefabPath`
- `List<Path> prefabPaths`
- `HashSet<Path> prefabsBeingEdited`  
  _final_
- `Collection<PrefabEditingMetadata> prefabsBeingEditedInEditSession`
- `Collection<PrefabEditingMetadata> prefabsInSession`
- `long PROGRESS_UPDATE_INTERVAL_NANOS`  
  _final_
- `Path resolvedPath`
- `Transform returnLocation`
- `World returnWorld`
- `Path rootPath`
- `int[] rowGroups`
- `return rowGroups`
- `return rowGroups`
- `PrefabRowSplitMode rowSplitMode`
- `short s1`
- `PrefabEditSession session`
- `short slot`
- `World sourceWorld`
- `Vector3i spawnPoint`
- `Store<EntityStore> store`
- `Color tint`
- `FlatWorldGenProvider.Layer topLayer`
- `Transform transform`
- `TransformComponent transformComponent`
- `List<String> unprocessedPaths`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `World world`
- `World world`
- `World world`
- `World world`
- `String worldName`
- `String worldName`
- `World worldToRemove`
- `int yLevelForFlatWorldExclusive`
- `int yLevelToPastePrefabsAt`

#### Methods / Constructors

- **ctor** `accept(loadingState)`
- **ctor** `accept(loadingState)`
- **ctor** `add(newPath)`
- **ctor** `add(prefabPath)`
- **ctor** `add(playerUuid)`
- **ctor** `add(playerUuid)`
- **ctor** `add(prefabAccessor)`
- **ctor** `addError("server.commands.editprefab.error.loadingInProgress")`
- **ctor** `addError("server.commands.editprefab.error.processingFailed")`
- **ctor** `addError("server.commands.editprefab.error.noPrefabsFound")`
- **ctor** `addError("server.commands.editprefab.error.existingSession")`
- **ctor** `addError("server.commands.editprefab.error.loadFailed")`
- **method** `void applyWorldGenWorldConfig(@Nonnull PrefabEditorCreationContext context, int yLevelToPastePrefabsAt, @Nonnull WorldConfig worldConfig)`  
  _private_
- **ctor** `applyWorldGenWorldConfig(context, yLevelToPastePrefabsAt, worldConfig)`
- **method** `int[] calculateRowGroups(@Nonnull PrefabEditorCreationContext context, int prefabCount)`  
  _private_
- **method** `void cancelLoading(@Nonnull UUID playerUuid)`  
  _public_
- **ctor** `cancelLoading(playerUuid)`
- **ctor** `catch(IOException e)`
- **method** `CompletableFuture<Void> cleanupCancelledSession(@Nonnull UUID playerUuid, @Nonnull String worldName, @Nullable Consumer<PrefabLoadingState> progressCallback)`  
  _public_
- **method** `CompletableFuture<Void> cleanupCancelledSession(@Nonnull UUID playerUuid, @Nonnull String worldName)`  
  _public_
- **method** `return cleanupCancelledSession(playerUuid, worldName, null)`
- **method** `void clearLoadingState(@Nonnull UUID playerUuid)`  
  _public_
- **ctor** `clone()`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `contains(playerUuid)`
- **ctor** `contains(playerUuid)`
- **ctor** `containsKey(playerUUID)`
- **method** `return createEditSession(ref, prefabEditorCreationContext, true, componentAccessor)`
- **method** `return createEditSession(ref, prefabEditorCreationContext, false, componentAccessor, loadingState, progressCallback)`
- **method** `CompletableFuture<Void> createEditSession(@Nonnull Ref<EntityStore> ref, @Nonnull PrefabEditorCreationContext context, boolean createNewPrefab, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _private_
- **method** `return createEditSession(ref, context, createNewPrefab, componentAccessor, null, null)`
- **method** `CompletableFuture<Void> createEditSession(@Nonnull Ref<EntityStore> ref, @Nonnull PrefabEditorCreationContext context, boolean createNewPrefab, @Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nullable PrefabLoadingState loadingState, @Nullable Consumer<PrefabLoadingState> progressCallback)`  
  _private_
- **method** `CompletableFuture<Void> createEditSessionForNewPrefab(@Nonnull Ref<EntityStore> ref, @Nonnull Player editor, @Nonnull PrefabEditorCreationSettings settings, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `CompletableFuture<Void> exitEditSession(@Nonnull Ref<EntityStore> ref, @Nonnull World world, @Nonnull PlayerRef playerRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `finishProcessing(editor, playerRefComponent, true)`
- **ctor** `finishProcessing(editor, playerRefComponent, false)`
- **ctor** `for(CompletableFuture<IPrefabBuffer> initializationFuture : initializationFutures)`
- **ctor** `for(String unprocessedPath : unprocessedPaths)`
- **ctor** `for(int i = 0; i < prefabCount; i++)`
- **ctor** `for(PrefabEditingMetadata prefab : prefabsBeingEditedInEditSession)`
- **ctor** `for(PrefabEditingMetadata prefab : prefabsInSession)`
- **ctor** `forEnclosingClass()`
- **ctor** `get(playerUUID)`
- **ctor** `get(i)`
- **ctor** `get(prefabIndex)`
- **ctor** `get(i)`
- **ctor** `get(parentDir)`
- **method** `PrefabEditSession> getActiveEditSessions()`
- **method** `int getAmountOfBlocksBelowPrefab(int prefabHeight, int desiredYLevel)`  
  _private_
- **ctor** `getAsset(environmentId)`
- **ctor** `getCapacity()`
- **ctor** `getCurrentPhase()`
- **ctor** `getDefaultWorld()`
- **ctor** `getEventRegistry()`
- **ctor** `getHolder()`
- **ctor** `getHotbar()`
- **ctor** `getInventory()`
- **ctor** `getItemStack(slot)`
- **ctor** `getItemStack(s1)`
- **ctor** `getMovementStates()`
- **ctor** `getParent()`
- **method** `CompletableFuture<IPrefabBuffer> getPrefabBuffer(@Nonnull CommandSender sender, @Nonnull Path path)`  
  _private_
- **ctor** `getPrefabCreatingCompletableFuture(context, prefabEditSession, config)`
- **method** `CompletableFuture<World> getPrefabCreatingCompletableFuture(@Nonnull PrefabEditorCreationContext context, @Nonnull PrefabEditSession editSession, @Nonnull WorldConfig worldConfig)`  
  _private_
- **method** `PrefabEditSession getPrefabEditSession(@Nonnull UUID playerUUID)`  
  _public_
- **ctor** `getPrefabLoadingCompletableFuture(context, prefabEditSession, config, loadingState, progressCallback, playerUUID)`
- **method** `CompletableFuture<World> getPrefabLoadingCompletableFuture(@Nonnull PrefabEditorCreationContext context, @Nonnull PrefabEditSession editSession, @Nonnull WorldConfig worldConfig, @Nullable PrefabLoadingState loadingState, @Nullable Consumer<PrefabLoadingState> progressCallback, @Nonnull UUID playerUuid)`  
  _private_
- **ctor** `getPrefabPath()`
- **ctor** `getPrefabPaths()`
- **ctor** `getReference()`
- **ctor** `getRowSplitMode()`
- **method** `Path getSavePath(@Nonnull PrefabEditorCreationContext context)`  
  _private_
- **ctor** `getSpawnPoint()`
- **ctor** `getSpawnPoint(ref, componentAccessor)`
- **ctor** `getStore()`
- **ctor** `getTransformArrivedFrom()`
- **ctor** `getUnprocessedPrefabPaths()`
- **ctor** `getUsername()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getWeatherForecast(12)`
- **method** `String getWeatherFromEnvironment(@Nullable String environmentId)`  
  _private_
- **ctor** `getWeatherId()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld(worldName)`
- **method** `CompletableFuture<World> getWorldCreatingFuture(@Nonnull PrefabEditorCreationContext context, @Nonnull WorldConfig config)`  
  _private_
- **ctor** `getWorldName(context)`
- **method** `String getWorldName(@Nonnull PrefabEditorCreationContext context)`  
  _private_
- **ctor** `getWorldName(context)`
- **ctor** `givePrefabSelectorTool(playerComponent, playerRefComponent)`
- **method** `void givePrefabSelectorTool(@Nonnull Player playerComponent, @Nonnull PlayerRef playerRef)`  
  _private_
- **method** `boolean hasInProgressLoading(@Nonnull UUID playerUuid)`  
  _public_
- **ctor** `if(playerRefComponent != null)`
- **ctor** `if(world != null)`
- **ctor** `if(prefabEditorCreationContext == null)`
- **ctor** `if(prefabEditorCreationContext == null)`
- **ctor** `if(progressCallback == null)`
- **ctor** `if(phase != PrefabLoadingState.Phase.LOADING_PREFABS && phase != PrefabLoadingState.Phase.PASTING_PREFABS)`
- **ctor** `if(loadingState != null)`
- **ctor** `if(loadingState != null)`
- **ctor** `if(loadingState != null)`
- **ctor** `if(loadingState != null)`
- **ctor** `if(createNewPrefab)`
- **ctor** `if(future == null)`
- **ctor** `if(loadingState != null)`
- **ctor** `if(loadingState != null)`
- **ctor** `if(targetWorld == null)`
- **ctor** `if(loadingState != null)`
- **ctor** `if(loadingState != null)`
- **ctor** `if(environment == null)`
- **ctor** `if(weight > highestWeight[0])`
- **ctor** `if(parsed != null)`
- **ctor** `if(yLevelForFlatWorldExclusive - 2 >= 0)`
- **ctor** `if(loadingState != null)`
- **ctor** `if(prefabLoadingFuture == null)`
- **ctor** `if(loadingState != null)`
- **ctor** `if(prefabHeight > heightOfTallestPrefab)`
- **ctor** `if(loadingState != null)`
- **ctor** `if(rowSplitMode == PrefabRowSplitMode.BY_SPECIFIED_FOLDER)`
- **method** `else if(rowSplitMode == PrefabRowSplitMode.BY_ALL_SUBFOLDERS)`
- **ctor** `if(parentDir != null)`
- **ctor** `if(group == null)`
- **ctor** `if(returnWorld == null || returnLocation == null)`
- **ctor** `if(worldToRemove != null)`
- **ctor** `if(world != null)`
- **ctor** `if(session != null)`
- **method** `new IllegalArgumentException("Cannot have a negative y level for pasting prefabs")`
- **method** `new IllegalArgumentException("Cannot paste above or at the world height")`
- **ctor** `intValue()`
- **method** `boolean isEditingAPrefab(@Nonnull UUID playerUUID)`  
  _public_
- **method** `boolean isLoadingCancelled(@Nonnull UUID playerUuid)`  
  _public_
- **ctor** `isValid()`
- **ctor** `isWorldTickingEnabled()`
- **ctor** `join()`
- **ctor** `Layer()`
- **ctor** `Layer()`
- **ctor** `Layer()`
- **method** `CompletableFuture<Void> loadPrefabAndCreateEditSession(@Nonnull Ref<EntityStore> ref, @Nonnull Player editor, @Nonnull PrefabEditorCreationSettings settings, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return loadPrefabAndCreateEditSession(ref, editor, settings, componentAccessor, null)`
- **method** `CompletableFuture<Void> loadPrefabAndCreateEditSession(@Nonnull Ref<EntityStore> ref, @Nonnull Player editor, @Nonnull PrefabEditorCreationSettings settings, @Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nullable Consumer<PrefabLoadingState> progressCallback)`  
  _public_
- **ctor** `log("Error occurred during prefab editor session creation")`
- **ctor** `log("Aborting prefab editor creation for %s: world '%s' already exists", playerUuid, worldName)`
- **ctor** `markComplete()`
- **ctor** `min(desiredYLevel, 320 - prefabHeight)`
- **ctor** `nanoTime()`
- **ctor** `notifyProgress(progressCallback, prefabLoadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **method** `void notifyProgress(@Nullable Consumer<PrefabLoadingState> progressCallback, @Nonnull PrefabLoadingState loadingState)`  
  _private_
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **ctor** `notifyProgress(progressCallback, loadingState)`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList(initializationFutures.length)`
- **method** `void onPlayerAddedToWorld(@Nonnull AddPlayerToWorldEvent event)`  
  _public_
- **method** `void onPlayerReady(@Nonnull PlayerReadyEvent event)`  
  _private_
- **ctor** `onPrefabLoaded(pathForCallback)`
- **method** `void populateActiveEditSession(@Nonnull UUID playerUuid, @Nonnull PrefabEditSession editSession)`
- **method** `void populatePrefabsBeingEdited(@Nonnull Path prefabPath)`
- **method** `public PrefabEditSessionManager(@Nonnull JavaPlugin plugin)`
- **method** `new PrefabLoadingState()`
- **method** `new PrefabLoadingState()`
- **method** `new PrefabLoadingState()`
- **ctor** `put(playerUuid, editSession)`
- **ctor** `put(playerUUID, prefabEditSession)`
- **ctor** `registerGlobal(AddPlayerToWorldEvent.class, this::onPlayerAddedToWorld)`
- **ctor** `registerGlobal(PlayerReadyEvent.class, this::onPlayerReady)`
- **ctor** `remove(playerUUID)`
- **ctor** `remove(oldPath)`
- **ctor** `remove(playerUuid)`
- **ctor** `remove(playerUuid)`
- **ctor** `remove(playerUuid)`
- **ctor** `remove(playerUuid)`
- **ctor** `remove(playerUuid)`
- **ctor** `removeWorld(worldName)`
- **method** `void scheduleAnchorEntityRecreation(@Nonnull PrefabEditSession editSession)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_SOMETHING_WENT_WRONG)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_SOMETHING_WENT_WRONG)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_SOMETHING_WENT_WRONG)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_PREFAB_EDIT_SESSION_MANAGER_EXISTING_EDIT_SESSION)`
- **ctor** `setBlockTicking(enableTicking)`
- **ctor** `setCanSaveChunks(true)`
- **ctor** `setDeleteOnRemove(true)`
- **ctor** `setDeleteOnRemove(true)`
- **ctor** `setGameMode(GameMode.Creative)`
- **ctor** `setGameTimePaused(true)`
- **ctor** `setIsAllNPCFrozen(true)`
- **ctor** `setIsSpawnMarkersEnabled(false)`
- **ctor** `setLastNotifyTimeNanos(now)`
- **ctor** `setObjectiveMarkersEnabled(false)`
- **ctor** `setPhase(PrefabLoadingState.Phase.INITIALIZING)`
- **ctor** `setPhase(PrefabLoadingState.Phase.CREATING_WORLD)`
- **ctor** `setPhase(PrefabLoadingState.Phase.FINALIZING)`
- **ctor** `setPhase(PrefabLoadingState.Phase.LOADING_PREFABS)`
- **ctor** `setPhase(PrefabLoadingState.Phase.PASTING_PREFABS)`
- **ctor** `setPhase(PrefabLoadingState.Phase.CANCELLING)`
- **ctor** `setPhase(PrefabLoadingState.Phase.SHUTTING_DOWN_WORLD)`
- **ctor** `setPhase(PrefabLoadingState.Phase.DELETING_WORLD)`
- **ctor** `setPhase(PrefabLoadingState.Phase.SHUTDOWN_COMPLETE)`
- **ctor** `setSavingPlayers(true)`
- **ctor** `setSpawningNPC(false)`
- **ctor** `setTicking(enableTicking)`
- **ctor** `size()`
- **ctor** `thenApply(buffer -> { /* */ if (loadingState != null)`
- **ctor** `translation("server.commands.prefabeditsessionmanager.existingEditSession")`
- **ctor** `translation("server.commands.editprefab.somethingWentWrong")`
- **method** `void updatePathOfLoadedPrefab(@Nonnull Path oldPath, @Nonnull Path newPath)`  
  _public_
- **ctor** `values()`
- **ctor** `values()`
- **ctor** `while(prefabIndex < prefabCount)`
- **method** `new WorldConfig()`


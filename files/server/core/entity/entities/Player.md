# server/core/entity/entities/Player.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/Player.java`

## Types

### class `Player`

```java
public class Player extends LivingEntity implements CommandSender, PermissionHolder, MetricProvider
```

#### Fields

- `CameraManager cameraManagerComponent`
- `InteractionChain chain`
- `int clientViewRadius`  
  _private_
- `BuilderCodec<Player> CODEC`  
  _final_
- `CollisionResultComponent collisionResultComponent`
- `InteractionContext context`
- `PlayerConfigData data`  
  _private_
- `int DEFAULT_VIEW_RADIUS_CHUNKS`  
  _final_
- `PlayerReadyEvent> dispatcher`
- `double distA`
- `int distance`
- `< distance`
- `double distB`
- `ChangeGameModeEvent event`
- `boolean executeBlockDamage`  
  _public_
- `boolean executeTriggers`  
  _public_
- `return false`
- `return false`
- `return false`
- `boolean firstSpawn`  
  _private_
- `GameMode gameMode`  
  _private_
- `GameMode gameMode`
- `GameModeType gameModeType`
- `GameModeType gameModeType`
- `HotbarManager hotbarManager`  
  _private_
- `HudManager hudManager`  
  _final_
- `int i`
- `int index`
- `InteractionManager interactionManagerComponent`
- `String interactions`
- `Message itemNameMessage`
- `Message itemNameMessage`
- `int j`
- `double k`
- `long lastSpawnTimeNanos`  
  _protected_
- `long MAX_TELEPORT_INVULNERABILITY_MILLIS`  
  _final_
- `int MAX_VELOCITY_SAMPLE_COUNT`  
  _final_
- `MetricsRegistry<Player> METRICS_REGISTRY`  
  _final_
- `int mountEntityId`  
  _private_
- `MovementManager movementManagerComponent`
- `MovementManager movementManagerComponent`
- `MovementManager movementManagerComponent`
- `MovementStatesComponent movementStatesComponent`
- `Vector3d newPosition`
- `Vector3d newPosition`
- `int offset`
- `GameMode oldGameMode`
- `GameMode oldGameMode`
- `GameModeType oldGameModeType`
- `ScheduledFuture<?> oldTask`
- `boolean overrideBlockPlacementRestrictions`  
  _private_
- `PageManager pageManager`  
  _final_
- `PermissionsModule permissionsModule`
- `Player player`
- `KeyedCodec<PlayerConfigData> PLAYER_CONFIG_DATA`  
  _final_
- `BoundingBox playerBoundingBoxComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerConfigData playerConfigData`
- `Vector3d playerPosition`
- `PlayerRef playerRef`  
  _private_
- `PlayerRef playerRef`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `Vector3d posB`
- `Vector3d position`
- `Vector3d position`
- `int previousIndex`
- `AtomicInteger readyId`  
  _final_
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `long RESPAWN_INVULNERABILITY_TIME_NANOS`  
  _final_
- `Vector3d> respawnPointResult`
- `PlayerRespawnPointData[] respawnPoints`
- `Vector3d respawnPosition`
- `int result`
- `return result`
- `RootInteraction rootInteraction`
- `PlayerSettings settings`
- `List<PlayerRespawnPointData> sortedRespawnPoints`
- `int soundEventIndex`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerComponent`
- `ScheduledFuture<?> task`
- `ScheduledFuture<?> task`
- `ScheduledFuture<?> task`
- `ChunkTracker tracker`
- `ChunkTracker tracker`
- `ItemStackSlotTransaction transaction`
- `return transaction`
- `Transform transform`
- `return transform`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `int VELOCITY_SAMPLE_LENGTH`  
  _final_
- `int velocitySampleCount`  
  _private_
- `int velocitySampleIndex`  
  _private_
- `double[] velocitySamples`  
  _final_
- `double[][] velocitySampleWeights`  
  _final_
- `AtomicReference<ScheduledFuture<?>> waitingForClientReady`  
  _final_
- `double[] weights`
- `WindowManager windowManager`  
  _final_
- `World world`
- `World world`
- `World world`
- `World world`
- `WorldMapTracker worldMapTracker`  
  _final_
- `Transform worldSpawnPoint`
- `return worldSpawnPoint`
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **ctor** `add(deltaX, deltaY, deltaZ)`
- **method** `void addLocationChange(@Nonnull Ref<EntityStore> ref, double deltaX, double deltaY, double deltaZ, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `applyDefaultSettings()`
- **method** `void applyMovementStates(@Nonnull Ref<EntityStore> ref, @Nonnull SavedMovementStates savedMovementStates, @Nonnull MovementStates movementStates, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `assign(position)`
- **method** `new AtomicInteger()`
- **ctor** `build()`
- **method** `boolean canApplyItemStackPenalties(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `cancel(false)`
- **ctor** `cancel(false)`
- **ctor** `cancel(false)`
- **method** `boolean canDecreaseItemStackDurability(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `new ChangeGameModeEvent(gameMode)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear(this, holder)`
- **ctor** `clear()`
- **ctor** `closeAllWindows()`
- **ctor** `compare(distA, distB)`
- **method** `void configTriggerBlockProcessing(boolean triggers, boolean blockDamage, @Nonnull CollisionResultComponent collisionResultComponent)`  
  _public_
- **ctor** `consumeIsDirty()`
- **method** `void copyFrom(@Nonnull Player oldPlayerComponent)`  
  _public_
- **ctor** `copyFrom(oldPlayerComponent.worldMapTracker)`
- **method** `Inventory createDefaultInventory()`  
  _protected_
- **ctor** `defaults()`
- **ctor** `disableTriggerBlocks()`
- **ctor** `disconnect("Player removed from world!")`
- **ctor** `distanceSquaredTo(posA.x, playerPosition.y, posA.z)`
- **ctor** `distanceSquaredTo(posB.x, playerPosition.y, posB.z)`
- **ctor** `enableTriggerBlocks()`
- **method** `Vector3d> ensureNoCollisionAtRespawnPosition(PlayerRespawnPointData playerRespawnPointData, Box playerHitbox, World world)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `fill(this.velocitySamples, 0.0D)`
- **ctor** `for(int i = 0; i < 4; i++)`
- **ctor** `for(int j = 0; j < this.velocitySampleCount - 1; j++)`
- **ctor** `for(PlayerRespawnPointData respawnPoint : sortedRespawnPoints)`
- **ctor** `for(int distance = 1; distance <= 2; distance++)`
- **ctor** `for(offset = -distance; offset <= distance; offset++)`
- **ctor** `for(offset = -distance + 1; offset < distance; offset++)`
- **ctor** `fromGameMode(oldGameMode)`
- **ctor** `fromGameMode(gameMode)`
- **ctor** `fromGameMode(gameMode)`
- **ctor** `get()`
- **ctor** `getAndSet(task)`
- **method** `int getClientViewRadius()`  
  _public_
- **method** `Player> getComponentType()`
- **method** `String getDisplayName()`  
  _public_
- **method** `GameMode getGameMode()`  
  _public_
- **ctor** `getGameMode()`
- **method** `HotbarManager getHotbarManager()`  
  _public_
- **method** `HudManager getHudManager()`  
  _public_
- **ctor** `getInteractionsOnEnter()`
- **method** `int getMountEntityId()`  
  _public_
- **ctor** `getPacketHandler()`
- **method** `PageManager getPageManager()`  
  _public_
- **ctor** `getPlayerComponentType()`
- **method** `PlayerConfigData getPlayerConfigData()`  
  _public_
- **method** `PacketHandler getPlayerConnection()`  
  _public_
- **method** `PlayerRef getPlayerRef()`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getRespawnPoints()`
- **method** `Transform getRespawnPosition(@Nonnull Ref<EntityStore> ref, @Nonnull String worldName, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `getRespawnPosition()`
- **ctor** `getRespawnPosition()`
- **ctor** `getRootInteractionOrUnknown(interactions)`
- **method** `long getSinceLastSpawnNanos()`  
  _public_
- **ctor** `getSoundEventIndex("SFX_Item_Break")`
- **ctor** `getSpawnPoint(ref, componentAccessor)`
- **ctor** `getSpawnPoint(ref, componentAccessor)`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getUsername()`
- **method** `int getViewRadius()`  
  _public_
- **method** `WindowManager getWindowManager()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **method** `WorldMapTracker getWorldMapTracker()`  
  _public_
- **method** `void handleClientReady(boolean forced)`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **method** `boolean hasPermission(@Nonnull String id)`  
  _public_
- **method** `boolean hasPermission(@Nonnull String id, boolean def)`  
  _public_
- **method** `boolean hasSpawnProtection()`  
  _public_
- **method** `new HotbarManager()`
- **method** `new HudManager()`
- **ctor** `if(ref != null)`
- **ctor** `if(ref == null)`
- **ctor** `if(position != null)`
- **ctor** `if(triggers || blockDamage)`
- **ctor** `if(dt == 0.0D)`
- **ctor** `if(this.velocitySampleIndex >= 12)`
- **ctor** `if(this.velocitySampleCount < 2)`
- **ctor** `if(this.velocitySampleCount < 2)`
- **ctor** `if(previousIndex < 4)`
- **ctor** `if(respawnPoints == null || respawnPoints.length == 0)`
- **ctor** `if(oldGameMode != gameMode)`
- **ctor** `if(gameMode == null)`
- **ctor** `if(oldGameMode != null)`
- **ctor** `if(gameMode == GameMode.Creative)`
- **ctor** `if(gameMode == GameMode.Creative)`
- **ctor** `init(this.legacyUuid, this.playerRef)`
- **method** `void init(@Nonnull UUID uuid, @Nonnull PlayerRef playerRef)`  
  _public_
- **ctor** `init(playerRef)`
- **ctor** `init(playerRef, this.windowManager)`
- **ctor** `initChain(InteractionType.EntityStatEffect, context, rootInteraction, true)`
- **method** `void initGameMode(@Nonnull Ref<EntityStore> playerRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `new Inventory()`
- **method** `boolean isFirstSpawn()`  
  _public_
- **method** `boolean isHiddenFromLivingEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean isOverrideBlockPlacementRestrictions()`  
  _public_
- **method** `boolean isWaitingForClientReady()`  
  _public_
- **ctor** `log("Player removed from world! %s", this)`
- **ctor** `log("Assigning default gamemode %s to player!", gameMode)`
- **ctor** `markChanged()`
- **method** `void markNeedsSave()`  
  _public_
- **ctor** `markPendingCollisionCheck()`
- **method** `void moveTo(@Nonnull Ref<EntityStore> ref, double locX, double locY, double locZ, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `moveTo(ref, locX, locY, locZ, componentAccessor)`
- **method** `void notifyPickupItem(@Nonnull Ref<EntityStore> ref, @Nonnull ItemStack itemStack, @Nullable Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `of(Boolean.TRUE, respawnPosition)`
- **ctor** `of(Boolean.TRUE, newPosition)`
- **ctor** `of(Boolean.TRUE, newPosition)`
- **ctor** `of(Boolean.TRUE, newPosition)`
- **ctor** `of(Boolean.TRUE, newPosition)`
- **ctor** `of(Boolean.FALSE, respawnPosition)`
- **method** `new PageManager()`
- **method** `new PlayerConfigData()`
- **ctor** `playSoundEvent2dToPlayer(playerRefComponent, soundEventIndex, SoundCategory.SFX)`
- **method** `void processVelocitySample(double dt, @Nonnull Vector3d position, @Nonnull Velocity velocity)`  
  _public_
- **ctor** `queueExecuteChain(chain)`
- **method** `boolean remove()`  
  _public_
- **ctor** `removeFromStore()`
- **ctor** `removeFromStore()`
- **ctor** `resetCamera(playerRef)`
- **ctor** `resetHud(this.playerRef)`
- **method** `void resetManagers(@Nonnull Holder<EntityStore> holder)`  
  _public_
- **ctor** `resetUserInterface(this.playerRef)`
- **method** `void resetVelocity(@Nonnull Velocity velocity)`  
  _public_
- **ctor** `return(playerComponent.gameMode != GameMode.Creative)`
- **ctor** `return(playerComponent.gameMode != GameMode.Creative)`
- **ctor** `runOnSwitchToGameMode(playerRef, gameMode)`
- **method** `void runOnSwitchToGameMode(@Nonnull Ref<EntityStore> ref, @Nonnull GameMode gameMode)`  
  _static_
- **method** `CompletableFuture<Void> saveConfig(@Nonnull World world, @Nonnull Holder<EntityStore> holder)`  
  _public_
- **method** `void sendInventory()`  
  _public_
- **method** `void sendMessage(@Nonnull Message message)`  
  _public_
- **ctor** `sendMessage(message)`
- **ctor** `sendSettings(world)`
- **ctor** `set(this.velocitySamples[0], this.velocitySamples[1], this.velocitySamples[2])`
- **method** `void setClientViewRadius(int clientViewRadius)`  
  _public_
- **method** `void setFirstSpawn(boolean firstSpawn)`  
  _public_
- **method** `void setGameMode(@Nonnull Ref<EntityStore> playerRef, @Nonnull GameMode gameMode, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `setGameModeInternal(playerRef, gameMode, movementManagerComponent, componentAccessor)`
- **method** `void setGameModeInternal(@Nonnull Ref<EntityStore> playerRef, @Nonnull GameMode gameMode, @Nonnull MovementManager movementManager, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `Inventory setInventory(Inventory inventory)`  
  _public_
- **method** `return setInventory(inventory, true)`
- **method** `void setLastSpawnTimeNanos(long lastSpawnTimeNanos)`  
  _public_
- **method** `void setMountEntityId(int mountEntityId)`  
  _public_
- **method** `void setNetworkId(int id)`  
  _public_
- **method** `void setOverrideBlockPlacementRestrictions(@Nonnull Ref<EntityStore> ref, boolean overrideBlockPlacementRestrictions, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setRotation(Vector3f.ZERO)`
- **ctor** `setRotation(Vector3f.ZERO)`
- **ctor** `setZero()`
- **ctor** `setZero()`
- **method** `void startClientReadyTimeout()`  
  _public_
- **method** `new Throwable()`
- **ctor** `toList()`
- **method** `MetricResults toMetricResults()`  
  _public_
- **ctor** `toMetricResults(this)`
- **ctor** `toNanos(3000L)`
- **method** `String toString()`  
  _public_
- **method** `void unloadFromWorld()`  
  _public_
- **ctor** `unloadFromWorld()`
- **method** `ItemStackSlotTransaction updateItemStackDurability(@Nonnull Ref<EntityStore> ref, @Nonnull ItemStack itemStack, ItemContainer container, int slotId, double durabilityChange, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `updateItemStackDurability(ref, itemStack, container, slotId, durabilityChange, componentAccessor)`
- **ctor** `validateWindows()`
- **method** `new Vector3d(respawnPosition.x + offset, respawnPosition.y, respawnPosition.z - distance)`
- **method** `new Vector3d(respawnPosition.x + offset, respawnPosition.y, respawnPosition.z + distance)`
- **method** `new Vector3d(respawnPosition.x - distance, respawnPosition.y, respawnPosition.z + offset)`
- **method** `new Vector3d(respawnPosition.x + distance, respawnPosition.y, respawnPosition.z + offset)`
- **method** `new WindowManager()`
- **method** `new WorldMapTracker(this)`


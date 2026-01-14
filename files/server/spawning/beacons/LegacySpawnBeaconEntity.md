# server/spawning/beacons/LegacySpawnBeaconEntity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/beacons/LegacySpawnBeaconEntity.java`

## Types

### class `LegacySpawnBeaconEntity`

```java
public class LegacySpawnBeaconEntity extends Entity /* */
```

#### Fields

- `BeaconNPCSpawn beaconSpawn`
- `BuilderCodec<LegacySpawnBeaconEntity> CODEC`  
  _final_
- `InitialBeaconDelay delay`
- `Instant despawnSelfAfter`  
  _private_
- `DisplayNameComponent displayNameComponent`
- `LegacySpawnBeaconEntity entity`
- `EntityGroup entityGroup`
- `return false`
- `return false`
- `FlockMembership flockMembershipComponent`
- `Ref<EntityStore> flockReference`
- `FloodFillPositionSelector floodFillPositionSelectorComponent`
- `FloodFillPositionSelector floodFillPositionSelectorComponent`
- `Holder<EntityStore> holder`
- `Holder<EntityStore> holder`
- `return holder`
- `double[] initialSpawnDelay`
- `int lastPlayerCount`  
  _private_
- `LegacySpawnBeaconEntity legacySpawnBeaconComponent`
- `LegacySpawnBeaconEntity legacySpawnBeaconComponent`
- `LegacySpawnBeaconEntity legacySpawnBeaconComponent`
- `LegacySpawnBeaconEntity legacySpawnBeaconComponent`
- `Model model`
- `ModelAsset modelAsset`
- `String modelName`
- `Instant nextSpawnAfter`  
  _private_
- `boolean nextSpawnAfterRealtime`  
  _private_
- `Duration nextValue`
- `Duration nextValue`
- `NPCEntity npcComponent`
- `UUID objectiveUUID`  
  _protected_
- `boolean realtime`
- `Ref<EntityStore> ref`
- `Role role`
- `BeaconNPCSpawn spawn`
- `BeaconNPCSpawn spawn`
- `Duration[] spawnAfterRange`
- `Duration[] spawnAfterRange`
- `int spawnAttempts`  
  _private_
- `SpawnBeaconReference spawnBeaconReference`
- `String spawnConfigId`  
  _private_
- `String spawnConfigId`
- `BeaconSpawnController spawnController`  
  _private_
- `String spawnState`
- `BeaconSpawnWrapper spawnWrapper`  
  _private_
- `String suppression`
- `Player targetPlayerComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `build()`
- **method** `void clearDespawnTimer(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `clearUnspawnableNPCs()`
- **method** `LegacySpawnBeaconEntity> create(@Nonnull BeaconSpawnWrapper spawnWrapper, @Nonnull Vector3d position, @Nonnull Vector3f rotation, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `createHolder(spawnWrapper, position, rotation)`
- **method** `Holder<EntityStore> createHolder(@Nonnull BeaconSpawnWrapper spawnWrapper, @Nonnull Vector3d position, @Nonnull Vector3f rotation)`  
  _static_
- **ctor** `createUnitScaleModel(modelAsset)`
- **ctor** `forceRebuildCache()`
- **ctor** `getAsset(modelName)`
- **method** `LegacySpawnBeaconEntity> getComponentType()`
- **ctor** `getComponentType(LegacySpawnBeaconEntity.class)`
- **method** `Instant getDespawnSelfAfter()`  
  _public_
- **ctor** `getId()`
- **ctor** `getInitialSpawnDelay()`
- **method** `int getLastPlayerCount()`  
  _public_
- **ctor** `getModel()`
- **method** `Instant getNextSpawnAfter()`  
  _public_
- **ctor** `getNpcSpawnState()`
- **method** `UUID getObjectiveUUID()`  
  _public_
- **ctor** `getRole()`
- **ctor** `getSpawn()`
- **ctor** `getSpawn()`
- **ctor** `getSpawn()`
- **ctor** `getSpawnAfterGameTimeRange()`
- **ctor** `getSpawnAfterRealTimeRange()`
- **method** `int getSpawnAttempts()`  
  _public_
- **method** `String getSpawnConfigId()`  
  _public_
- **method** `BeaconSpawnController getSpawnController()`  
  _public_
- **ctor** `getSpawnMarkerModel()`
- **ctor** `getSpawnSuppression()`
- **method** `BeaconSpawnWrapper getSpawnWrapper()`  
  _public_
- **ctor** `if(realtime)`
- **ctor** `if(spawnState != null)`
- **ctor** `if(modelAsset == null)`
- **ctor** `if(initialSpawnDelay != null)`
- **method** `boolean isCollidable()`  
  _public_
- **method** `boolean isHiddenFromLivingEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean isNextSpawnAfterRealtime()`  
  _public_
- **ctor** `isRespawnRealtime()`
- **method** `public LegacySpawnBeaconEntity(@Nullable World world)`
- **method** `private LegacySpawnBeaconEntity()`
- **method** `new LegacySpawnBeaconEntity()`
- **ctor** `markChunkDirty(componentAccessor)`
- **ctor** `markChunkDirty(componentAccessor)`
- **ctor** `markChunkDirty(componentAccessor)`
- **method** `void markNPCUnspawnable(int roleIndex)`  
  _public_
- **ctor** `markNPCUnspawnable(roleIndex)`
- **ctor** `markNPCUnspawnable(roleIndex)`
- **method** `void moveTo(@Nonnull Ref<EntityStore> ref, double locX, double locY, double locZ, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `moveTo(ref, locX, locY, locZ, componentAccessor)`
- **ctor** `newHolder()`
- **method** `void notifyFailedSpawn()`  
  _public_
- **method** `void notifySpawn(@Nonnull Player target, @Nonnull Ref<EntityStore> spawnedEntity, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `of(ref, legacySpawnBeaconComponent)`
- **ctor** `plus(nextValue)`
- **ctor** `plus(nextValue)`
- **ctor** `plus(duration)`
- **method** `void prepareNextSpawnTimer(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `boolean prepareSpawnContext(@Nonnull Vector3d playerPosition, int spawnsThisRound, int roleIndex, @Nonnull SpawningContext spawningContext, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `prepareSpawnContext(playerPosition, spawnsThisRound, roleIndex, spawningContext, this.spawnWrapper)`
- **ctor** `processSpawn(spawnedEntity, target, store)`
- **ctor** `processSpawn(member, player, store)`
- **method** `void processSpawn(@Nonnull Ref<EntityStore> ref, @Nonnull Player target, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `randomDuration(spawnAfterRange[0], spawnAfterRange[1])`
- **ctor** `randomDuration(spawnAfterRange[0], spawnAfterRange[1])`
- **ctor** `refreshTimeoutCounter()`
- **ctor** `setCalculatePositionsAfter(SpawnBeaconSystems.POSITION_CALCULATION_DELAY_RANGE[1])`
- **method** `void setLastPlayerCount(int lastPlayerCount)`  
  _public_
- **method** `void setObjectiveUUID(@Nullable UUID objectiveUUID)`  
  _public_
- **method** `void setSpawnAttempts(int spawnAttempts)`  
  _public_
- **method** `void setSpawnConfigId(String spawnConfigId)`  
  _private_
- **ctor** `setSpawnConfigId(spawnConfigId)`
- **method** `void setSpawnConfiguration(BeaconSpawnWrapper spawn)`  
  _private_
- **ctor** `setSpawnConfiguration(spawnWrapper)`
- **method** `void setSpawnController(@Nonnull BeaconSpawnController spawnController)`  
  _public_
- **method** `void setSpawnWrapper(BeaconSpawnWrapper spawnWrapper)`  
  _public_
- **method** `void setToDespawnAfter(@Nonnull Ref<EntityStore> ref, @Nullable Duration duration, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `setupInitialSpawnDelay(initialSpawnDelay)`
- **ctor** `super(world)`
- **method** `String toString()`  
  _public_


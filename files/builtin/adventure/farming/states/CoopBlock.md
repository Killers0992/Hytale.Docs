# builtin/adventure/farming/states/CoopBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/states/CoopBlock.java`

## Types

### class `CoopBlock`

```java
public class CoopBlock implements Component<ChunkStore>
```

#### Fields

- `int[] acceptedNpcGroupIndexes`
- `int amount`
- `Holder[] arrayOfHolder`
- `BuilderCodec<CoopBlock> CODEC`  
  _final_
- `BuilderCodec<CoopResident> CODEC`  
  _final_
- `List<ItemDrop> configuredItemDrops`
- `FarmingCoopAsset coopAsset`
- `FarmingCoopAsset coopAsset`
- `FarmingCoopAsset coopAsset`
- `FarmingCoopAsset coopAsset`
- `FarmingCoopAsset coopAsset`
- `FarmingCoopAsset coopAsset`
- `FarmingCoopAsset coopAsset`
- `String coopAssetId`  
  _protected_
- `CoopResidentComponent coopResidentComponent`
- `CoopResidentComponent coopResidentComponent`
- `CoopResidentComponent coopResidentComponent`
- `Instant currentTime`
- `DeathComponent deathComponent`
- `boolean deployed`
- `boolean deployedToWorld`  
  _protected_
- `ItemDropList dropListAsset`
- `Vector3d dropPosition`
- `Ref<EntityStore> entityRef`
- `PersistentRef entityUuid`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `LocalDateTime gameDateTime`
- `int gameHour`
- `int gameHour`
- `Instant gameTime`
- `List<ItemStack> generatedItemDrops`
- `Duration harvestDiff`
- `long hoursSinceLastHarvest`
- `int i`
- `ItemContainer itemContainer`  
  _protected_
- `Instant lastProduced`
- `Instant lastProduced`  
  _protected_
- `Vector3i location`
- `HytaleLogger LOGGER`
- `int maxTime`
- `CapturedNPCMetadata metadata`
- `CapturedNPCMetadata metadata`  
  _protected_
- `int minTime`
- `int minutes`
- `int nextScheduledHour`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `String npcDropListName`
- `NPCPlugin npcModule`
- `String npcName`
- `NPCEntity> npcPair`
- `Ref<EntityStore> npcRef`
- `int npcRoleIndex`
- `int npcRoleIndex`
- `return null`
- `return null`
- `PersistentRef persistentRef`
- `PersistentRef persistentRef`
- `PersistentRef persistentRef`
- `PersistentRef persistentRef`  
  _protected_
- `int produceCount`
- `< produceCount`
- `String> produceDropsMap`
- `float radiansPerSpawn`
- `ThreadLocalRandom random`
- `Ref<EntityStore> ref`
- `ArrayList<ItemStack> remainder`
- `ArrayList<ItemStack> remainder`
- `CoopResident removedResident`
- `boolean residentDeployed`
- `PersistentRef residentEntityId`
- `CapturedNPCMetadata residentMeta`
- `CapturedNPCMetadata residentMeta`
- `CoopResident residentRecord`
- `List<CoopResident> residents`  
  _protected_
- `Vector3d residentSpawnLocation`
- `ArrayList<CoopResident> residentsToRemove`
- `IntRange roamTimeRange`
- `IntRange roamTimeRange`
- `Builder<Role> roleBuilder`
- `SpawningContext spawningContext`
- `Vector3d spawnOffsetIteration`
- `String STATE_PRODUCE`  
  _final_
- `TagSetPlugin.TagSetLookup tagSetPlugin`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `add(residentRecord)`
- **ctor** `add(spawnOffsetIteration)`
- **ctor** `add(resident)`
- **ctor** `add(resident)`
- **ctor** `add(resident)`
- **ctor** `addAll(residents)`
- **ctor** `addItemStack(item)`
- **ctor** `addItemStacks(generatedItemDrops)`
- **ctor** `assign(coopLocation)`
- **ctor** `between(lastProduced, currentTime)`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `clear()`
- **ctor** `clone()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `public CoopBlock()`
- **method** `public CoopBlock(String farmingCoopId, List<CoopResident> residents, ItemContainer itemContainer)`
- **method** `new CoopBlock(this.coopAssetId, this.residents, this.itemContainer)`
- **method** `public CoopResident()`
- **method** `public CoopResident(CapturedNPCMetadata metadata, PersistentRef persistentRef, Instant lastProduced)`
- **method** `new CoopResidentComponent()`
- **ctor** `current()`
- **method** `void ensureNoResidentsInWorld(Store<EntityStore> store)`  
  _public_
- **method** `void ensureSpawnResidentsInWorld(World world, Store<EntityStore> store, Vector3d coopLocation, Vector3d spawnOffset)`  
  _public_
- **ctor** `first()`
- **ctor** `for(int group : acceptedNpcGroupIndexes)`
- **ctor** `for(CoopResident resident : this.residents)`
- **ctor** `for(int i = 0; i < produceCount; i++)`
- **ctor** `for(ItemDrop drop : configuredItemDrops)`
- **ctor** `for(CoopResident resident : this.residents)`
- **ctor** `for(CoopResident resident : this.residents)`
- **ctor** `for(CoopResident resident : residentsToRemove)`
- **ctor** `for(CoopResident resident : this.residents)`
- **ctor** `for(CoopResident resident : this.residents)`
- **ctor** `forEnclosingClass()`
- **method** `void gatherProduceFromInventory(ItemContainer playerInventory)`  
  _public_
- **method** `void generateProduceToInventory(WorldTimeResource worldTimeResource)`  
  _public_
- **ctor** `generateProduceToInventory(worldTimeResource)`
- **ctor** `get(NPCGroup.class)`
- **ctor** `get(npcName)`
- **ctor** `get()`
- **ctor** `getAcceptedNpcGroupIndexes()`
- **ctor** `getAsset(this.coopAssetId)`
- **ctor** `getAsset(npcDropListName)`
- **method** `CoopBlock> getComponentType()`
- **method** `boolean getCoopAcceptsNPCGroup(int npcRoleIndex)`  
  _public_
- **method** `FarmingCoopAsset getCoopAsset()`  
  _public_
- **ctor** `getCoopAsset()`
- **ctor** `getCoopAsset()`
- **ctor** `getCoopAsset()`
- **ctor** `getCoopAsset()`
- **ctor** `getCoopAsset()`
- **ctor** `getCoopAsset()`
- **ctor** `getCoopAsset()`
- **ctor** `getCoopBlockStateComponentType()`
- **ctor** `getCurrentHour()`
- **ctor** `getCurrentHour()`
- **ctor** `getDeployedToWorld()`
- **ctor** `getDeployedToWorld()`
- **method** `boolean getDeployedToWorld()`  
  _public_
- **ctor** `getGameDateTime()`
- **ctor** `getGameTime()`
- **ctor** `getGameTime()`
- **ctor** `getInclusiveMax()`
- **ctor** `getInclusiveMin()`
- **ctor** `getLastProduced()`
- **method** `Instant getLastProduced()`  
  _public_
- **ctor** `getMaxResidents()`
- **ctor** `getMetadata()`
- **ctor** `getMetadata()`
- **method** `CapturedNPCMetadata getMetadata()`  
  _public_
- **ctor** `getMinute()`
- **ctor** `getName(npcRoleIndex)`
- **method** `Instant getNextScheduledTick(WorldTimeResource worldTimeResource)`  
  _public_
- **ctor** `getPersistentRef()`
- **ctor** `getPersistentRef()`
- **ctor** `getPersistentRef()`
- **method** `PersistentRef getPersistentRef()`  
  _public_
- **ctor** `getProduceDrops()`
- **ctor** `getRandomQuantity(random)`
- **ctor** `getResidentRoamTime()`
- **ctor** `getResidentRoamTime()`
- **ctor** `getRoleIndex()`
- **ctor** `getRoleIndex()`
- **method** `void handleBlockBroken(World world, WorldTimeResource worldTimeResource, Store<EntityStore> store, int blockX, int blockY, int blockZ)`  
  _public_
- **method** `void handleResidentDespawn(UUID entityUuid)`  
  _public_
- **method** `boolean hasProduce()`  
  _public_
- **ctor** `if(coopAsset == null)`
- **ctor** `if(coopAsset == null)`
- **ctor** `if(npcComponent == null)`
- **ctor** `if(coopResidentComponent != null)`
- **ctor** `if(uuidComponent == null)`
- **ctor** `if(coopAsset == null)`
- **ctor** `if(acceptedNpcGroupIndexes == null)`
- **ctor** `if(coopAsset == null)`
- **ctor** `if(lastProduced == null)`
- **ctor** `if(npcDropListName == null)`
- **ctor** `if(dropListAsset == null)`
- **ctor** `if(amount > 0)`
- **ctor** `if(coopAsset == null)`
- **ctor** `if(residentDeployed || residentEntityId != null)`
- **ctor** `if(roleBuilder == null)`
- **ctor** `if(npcPair == null)`
- **ctor** `if(uuidComponent == null)`
- **ctor** `if(!deployed && entityUuid == null)`
- **ctor** `if(entityRef == null)`
- **ctor** `if(coopResidentComponent == null)`
- **ctor** `if(deathComponent != null)`
- **ctor** `if(coopAsset == null)`
- **ctor** `if(roamTimeRange == null)`
- **ctor** `if(coopAsset == null)`
- **ctor** `if(roamTimeRange == null)`
- **method** `else if(gameHour > maxTime)`
- **ctor** `if(resident.persistentRef == null)`
- **ctor** `if(removedResident == null)`
- **ctor** `if(arrayOfHolder.length > 0)`
- **ctor** `if(persistentRef == null)`
- **ctor** `if(ref == null)`
- **ctor** `includes(gameHour)`
- **ctor** `isEmpty()`
- **ctor** `log("Tried to create ItemDrop for non-existent item in drop list id '%s'", npcDropListName)`
- **method** `new PersistentRef()`
- **method** `new PersistentRef()`
- **ctor** `plus(nextScheduledHour * 60L - minutes, ChronoUnit.MINUTES)`
- **ctor** `populateDrops(configuredItemDrops, random::nextDouble, npcDropListName)`
- **ctor** `remove(resident)`
- **ctor** `remove(removedResident)`
- **ctor** `requireNonNull(random)`
- **ctor** `rotateY(radiansPerSpawn)`
- **ctor** `second()`
- **ctor** `setCoopLocation(coopLocation)`
- **ctor** `setDeployedToWorld(false)`
- **ctor** `setDeployedToWorld(false)`
- **ctor** `setDeployedToWorld(false)`
- **ctor** `setDeployedToWorld(true)`
- **ctor** `setDeployedToWorld(false)`
- **method** `void setDeployedToWorld(boolean deployedToWorld)`  
  _public_
- **ctor** `setLastProduced(currentTime)`
- **ctor** `setLastProduced(currentTime)`
- **method** `void setLastProduced(Instant lastProduced)`  
  _public_
- **ctor** `setMarkedForDespawn(true)`
- **ctor** `setPersistentRef(null)`
- **ctor** `setPersistentRef(null)`
- **ctor** `setPersistentRef(null)`
- **ctor** `setPersistentRef(persistentRef)`
- **ctor** `setPersistentRef(null)`
- **method** `void setPersistentRef(@NullableDecl PersistentRef persistentRef)`  
  _public_
- **method** `boolean shouldResidentsBeInCoop(WorldTimeResource worldTimeResource)`  
  _public_
- **method** `new SpawningContext()`
- **ctor** `toHours()`
- **ctor** `tryGetCachedValidRole(npcRoleIndex)`
- **method** `boolean tryPutResident(CapturedNPCMetadata metadata, WorldTimeResource worldTimeResource)`  
  _public_
- **method** `boolean tryPutWildResidentFromWild(Store<EntityStore> store, Ref<EntityStore> entityRef, WorldTimeResource worldTimeResource, Vector3i coopLocation)`  
  _public_
- **method** `new Vector3i(blockX, blockY, blockZ)`

### class `CoopResident`

```java
static class CoopResident
```

#### Fields

- `BuilderCodec<CoopResident> CODEC`  
  _final_
- `boolean deployedToWorld`  
  _protected_
- `Instant lastProduced`  
  _protected_
- `CapturedNPCMetadata metadata`  
  _protected_
- `PersistentRef persistentRef`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CoopResident()`
- **method** `public CoopResident(CapturedNPCMetadata metadata, PersistentRef persistentRef, Instant lastProduced)`
- **method** `boolean getDeployedToWorld()`  
  _public_
- **method** `Instant getLastProduced()`  
  _public_
- **method** `CapturedNPCMetadata getMetadata()`  
  _public_
- **method** `PersistentRef getPersistentRef()`  
  _public_
- **method** `void setDeployedToWorld(boolean deployedToWorld)`  
  _public_
- **method** `void setLastProduced(Instant lastProduced)`  
  _public_
- **method** `void setPersistentRef(@NullableDecl PersistentRef persistentRef)`  
  _public_


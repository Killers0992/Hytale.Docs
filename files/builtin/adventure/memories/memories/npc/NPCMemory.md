# builtin/adventure/memories/memories/npc/NPCMemory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/memories/npc/NPCMemory.java`

## Types

### class `NPCMemory`

```java
public class NPCMemory extends Memory /* */
```

#### Fields

- `BoundingBox boundingBox`
- `long capturedTimestamp`  
  _private_
- `BuilderCodec<NPCMemory> CODEC`  
  _final_
- `InstanceDiscoveryConfig discovery`
- `return false`
- `return false`
- `String foundLocationGeneralNameKey`  
  _private_
- `String foundLocationZoneNameKey`  
  _private_
- `String foundLocationZoneNameKey`
- `ChunkGenerator generator`
- `String ID`  
  _final_
- `InstanceWorldConfig instanceConfig`
- `boolean isMemoriesNameOverridden`  
  _private_
- `MemoriesGameplayConfig memoriesGameplayConfig`
- `MemoriesPlugin memoriesPlugin`
- `float memoryCatchItemLifetimeS`
- `Holder<EntityStore> memoryItemHolder`
- `Vector3d memoryItemHolderPosition`
- `ItemStack memoryItemStack`
- `String memoryTitleKey`  
  _private_
- `NPCEntity npcComponent`
- `NPCMemory npcMemory`
- `Ref<EntityStore> npcRef`
- `String npcRole`  
  _private_
- `EntityStore> npcSpatialResource`
- `TransformComponent npcTransformComponent`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `Player playerComponent`
- `PlayerMemories playerMemoriesComponent`
- `PlayerRef playerRefComponent`
- `Vector3d position`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `double radius`  
  _final_
- `int result`
- `return result`
- `ZoneBiomeResult result`
- `ObjectList<Ref<EntityStore>> results`
- `Role role`
- `int seed`
- `NPCMemory temp`
- `TransformComponent transformComponent`
- `World world`
- `IWorldGen worldGen`

#### Methods / Constructors

- **ctor** `addEntity(memoryItemHolder, AddReason.SPAWN)`
- **ctor** `build()`
- **ctor** `clone()`
- **ctor** `currentTimeMillis()`
- **method** `boolean equals(Object o)`  
  _public_
- **ctor** `findLocationZoneName(world, position)`
- **method** `String findLocationZoneName(World world, Vector3d position)`  
  _static_
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = results.iterator()`
- **method** `public GatherMemoriesSystem(double radius)`
- **ctor** `get()`
- **ctor** `get(InstanceWorldConfig.class)`
- **method** `long getCapturedTimestamp()`  
  _public_
- **ctor** `getDiscovery()`
- **method** `String getFoundLocationZoneNameKey()`  
  _public_
- **ctor** `getGenerator()`
- **method** `String getIconPath()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `Message getLocationMessage()`  
  _public_
- **ctor** `getNameTranslationKey()`
- **method** `String getNpcRole()`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `getRoleName()`
- **ctor** `getSeed()`
- **ctor** `getThreadLocalReferenceList()`
- **method** `String getTitle()`  
  _public_
- **ctor** `getTitleKey()`
- **method** `Message getTooltipText()`  
  _public_
- **method** `Message getUndiscoveredTooltipText()`  
  _public_
- **ctor** `getWorld()`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `hashCode(this.npcRole)`
- **ctor** `hashCode(this.isMemoriesNameOverridden)`
- **ctor** `hasNext()`
- **ctor** `if(this.isMemoriesNameOverridden)`
- **ctor** `if(this.foundLocationGeneralNameKey != null)`
- **ctor** `if(this.foundLocationZoneNameKey != null)`
- **ctor** `if(memoriesGameplayConfig != null)`
- **ctor** `if(boundingBox != null)`
- **ctor** `if(worldGen instanceof ChunkGenerator)`
- **ctor** `if(instanceConfig != null)`
- **ctor** `isMemoriesNameOverriden()`
- **ctor** `middleY()`
- **ctor** `name()`
- **ctor** `next()`
- **method** `private NPCMemory()`
- **method** `public NPCMemory(@Nonnull String npcRole, @Nonnull String nameTranslationKey, boolean isMemoriesNameOverridden)`
- **method** `new NPCMemory()`
- **method** `new NPCMemory()`
- **ctor** `processConfig()`
- **method** `void processConfig()`  
  _public_
- **ctor** `processConfig()`
- **ctor** `raw("???")`
- **ctor** `setInitialLifeTime(memoryCatchItemLifetimeS)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `translation("server.memories.general.discovered.tooltipText")`
- **ctor** `translation("server.memories.general.undiscovered.tooltipText")`
- **ctor** `translation(this.foundLocationGeneralNameKey)`
- **ctor** `translation("server.map.region." + this.foundLocationZoneNameKey)`

### class `GatherMemoriesSystem`

```java
static class GatherMemoriesSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `BoundingBox boundingBox`
- `InstanceDiscoveryConfig discovery`
- `String foundLocationZoneNameKey`
- `ChunkGenerator generator`
- `InstanceWorldConfig instanceConfig`
- `MemoriesGameplayConfig memoriesGameplayConfig`
- `MemoriesPlugin memoriesPlugin`
- `float memoryCatchItemLifetimeS`
- `Holder<EntityStore> memoryItemHolder`
- `Vector3d memoryItemHolderPosition`
- `ItemStack memoryItemStack`
- `NPCEntity npcComponent`
- `Ref<EntityStore> npcRef`
- `EntityStore> npcSpatialResource`
- `TransformComponent npcTransformComponent`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `Player playerComponent`
- `PlayerMemories playerMemoriesComponent`
- `PlayerRef playerRefComponent`
- `Vector3d position`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `double radius`  
  _final_
- `ZoneBiomeResult result`
- `ObjectList<Ref<EntityStore>> results`
- `Role role`
- `int seed`
- `NPCMemory temp`
- `TransformComponent transformComponent`
- `World world`
- `IWorldGen worldGen`

#### Methods / Constructors

- **ctor** `addEntity(memoryItemHolder, AddReason.SPAWN)`
- **ctor** `clone()`
- **ctor** `currentTimeMillis()`
- **ctor** `findLocationZoneName(world, position)`
- **method** `String findLocationZoneName(World world, Vector3d position)`  
  _static_
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = results.iterator()`
- **method** `public GatherMemoriesSystem(double radius)`
- **ctor** `get()`
- **ctor** `get(InstanceWorldConfig.class)`
- **ctor** `getDiscovery()`
- **ctor** `getGenerator()`
- **ctor** `getNameTranslationKey()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `getRoleName()`
- **ctor** `getSeed()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getTitleKey()`
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `if(memoriesGameplayConfig != null)`
- **ctor** `if(boundingBox != null)`
- **ctor** `if(worldGen instanceof ChunkGenerator)`
- **ctor** `if(instanceConfig != null)`
- **ctor** `isMemoriesNameOverriden()`
- **ctor** `middleY()`
- **ctor** `name()`
- **ctor** `next()`
- **method** `new NPCMemory()`
- **method** `new NPCMemory()`
- **ctor** `processConfig()`
- **ctor** `setInitialLifeTime(memoryCatchItemLifetimeS)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_


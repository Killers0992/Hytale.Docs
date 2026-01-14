# builtin/adventure/memories/memories/npc/NPCMemory$GatherMemoriesSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/memories/npc/NPCMemory$GatherMemoriesSystem.java`

## Types

### class `GatherMemoriesSystem`

```java
public class GatherMemoriesSystem extends EntityTickingSystem<EntityStore> /* */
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


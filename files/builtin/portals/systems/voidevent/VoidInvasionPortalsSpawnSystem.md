# builtin/portals/systems/voidevent/VoidInvasionPortalsSpawnSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/systems/voidevent/VoidInvasionPortalsSpawnSystem.java`

## Types

### class `VoidInvasionPortalsSpawnSystem`

```java
public class VoidInvasionPortalsSpawnSystem extends DelayedEntitySystem<EntityStore>
```

#### Fields

- `BlockType blockType`
- `Vector3d direction`
- `VoidEventConfig eventConfig`
- `SpatialHashGrid<Ref<EntityStore>> existingSpawners`
- `CompletableFuture<Vector3d> findPortalSpawnPos`  
  _private_
- `InvasionPortalConfig invasionPortalConfig`
- `int MAX_PORTALS`  
  _final_
- `NotNearAnyInHashGrid noNearbySpawners`
- `return null`
- `return null`
- `return null`
- `ObjectArrayList<Ref> objectArrayList`
- `Vector3d origin`
- `Collection<PlayerRef> playerRefs`
- `Transform playerTransform`
- `Vector3i portalBlockPos`
- `Vector3d portalPos`
- `PortalWorld portalWorld`
- `Ref<EntityStore> randomPlayer`
- `SpatialHashGrid<Ref<EntityStore>> spawners`
- `SpatialHashGrid<Ref<EntityStore>> spawners`
- `return spawners`
- `Vector3d spawnPos`
- `TransformComponent transformComponent`
- `VoidEvent voidEvent`
- `Ref<EntityStore> voidSpawner`
- `Holder<EntityStore> voidSpawnerHolder`
- `World world`

#### Methods / Constructors

- **ctor** `add(portalPos, voidSpawner)`
- **ctor** `add(0.0D, 5.0D, 0.0D)`
- **ctor** `addEntity(voidSpawnerHolder, AddReason.SPAWN)`
- **ctor** `catch(Throwable t)`
- **ctor** `cleanupAndGetSpawners(voidEvent)`
- **method** `SpatialHashGrid<Ref<EntityStore>> cleanupAndGetSpawners(VoidEvent voidEvent)`  
  _private_
- **ctor** `findPortalSpawnPosition(world, voidEvent, commandBuffer)`
- **method** `CompletableFuture<Vector3d> findPortalSpawnPosition(World world, VoidEvent voidEvent, CommandBuffer<EntityStore> commandBuffer)`  
  _private_
- **ctor** `findRandomPlayerTransform(world, commandBuffer)`
- **method** `Transform findRandomPlayerTransform(World world, CommandBuffer<EntityStore> commandBuffer)`  
  _private_
- **ctor** `for(PlayerRef playerRef : playerRefs)`
- **ctor** `getComponentType()`
- **ctor** `getConfig(world)`
- **ctor** `getDirection()`
- **ctor** `getInvasionPortalConfig()`
- **ctor** `getPlayerRefs()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getTransform()`
- **ctor** `getVoidSpawners()`
- **ctor** `getVoidSpawners()`
- **ctor** `getWorld()`
- **ctor** `if(this.findPortalSpawnPos == null)`
- **ctor** `if(portalPos == null)`
- **ctor** `if(eventConfig == null)`
- **ctor** `join()`
- **ctor** `log("Error trying to find a void event spawn position")`
- **ctor** `log("There's a Void Event entity but no void event config in the gameplay config")`
- **ctor** `newHolder()`
- **method** `new NotNearAnyInHashGrid(existingSpawners, 62.0D)`
- **ctor** `setBlock(portalBlockPos.x, portalBlockPos.y, portalBlockPos.z, blockType, 4)`
- **ctor** `super(2.0F)`
- **ctor** `thenAcceptAsync(chunk -> { BlockType blockType = invasionPortalConfig.getBlockType()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `toVector3i()`
- **method** `public VoidInvasionPortalsSpawnSystem()`


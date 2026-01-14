# server/core/modules/entity/player/PlayerSystems$PlayerAddedSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerSystems$PlayerAddedSystem.java`

## Types

### class `PlayerAddedSystem`

```java
public class PlayerAddedSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `DeathComponent deathComponent`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Message displayName`
- `WorldParticle[] firstSpawnParticles`
- `GameplayConfig gameplayConfig`
- `Message MESSAGE_SERVER_GENERAL_KILLED_BY_UNKNOWN`  
  _final_
- `MovementManager movementManagerComponent`
- `Message pendingDeathMessage`
- `PlayerWorldData perWorldData`
- `Player playerComponent`
- `PacketHandler playerConnection`
- `Inventory playerInventory`
- `PlayerRef playerRefComponent`
- `EntityStore> playerSpatialResource`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `RespawnPage respawnPage`
- `ObjectList<Ref<EntityStore>> results`
- `SpawnConfig spawnConfig`
- `WorldParticle[] spawnParticles`
- `TransformComponent transform`
- `World world`

#### Methods / Constructors

- **ctor** `add(ref)`
- **ctor** `getDeathMessage()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getFirstSpawnParticles()`
- **ctor** `getGameplayConfig()`
- **ctor** `getInventory()`
- **ctor** `getPacketHandler()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSpawnConfig()`
- **ctor** `getSpawnParticles()`
- **ctor** `getSpawnParticles()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getWorld()`
- **ctor** `if(deathComponent != null)`
- **ctor** `if(pendingDeathMessage == null)`
- **ctor** `if(transform != null)`
- **ctor** `if(firstSpawnParticles != null)`
- **ctor** `if(spawnParticles != null)`
- **ctor** `log("Player wasn't alive but didn't have a pending death message?")`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public PlayerAddedSystem(@Nonnull ComponentType<EntityStore, MovementManager> movementManagerComponentType)`
- **ctor** `requireNonNull(world, "world")`
- **ctor** `sendInventory()`
- **ctor** `setFirstSpawn(false)`
- **ctor** `translation("server.general.killedByUnknown")`
- **ctor** `tryFlush()`


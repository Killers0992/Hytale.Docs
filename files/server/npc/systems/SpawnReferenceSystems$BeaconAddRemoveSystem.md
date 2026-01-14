# server/npc/systems/SpawnReferenceSystems$BeaconAddRemoveSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/SpawnReferenceSystems$BeaconAddRemoveSystem.java`

## Types

### class `BeaconAddRemoveSystem`

```java
public class BeaconAddRemoveSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `LegacySpawnBeaconEntity> legacySpawnBeaconComponent`
- `LegacySpawnBeaconEntity legacySpawnBeaconComponent`
- `LegacySpawnBeaconEntity legacySpawnBeaconComponent`
- `Ref<EntityStore> markerReference`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> spawnBeaconRef`
- `BeaconSpawnController spawnController`
- `SpawnBeaconReference spawnReference`
- `SpawnBeaconReference spawnReferenceComponent`
- `SpawnBeaconReference> spawnReferenceComponentType`

#### Methods / Constructors

- **method** `public BeaconAddRemoveSystem(@Nonnull ComponentType<EntityStore, SpawnBeaconReference> spawnReferenceComponentType, @Nonnull ComponentType<EntityStore, LegacySpawnBeaconEntity> legacySpawnBeaconComponent)`
- **ctor** `getComponent(ref, this.spawnReferenceComponentType)`
- **ctor** `getComponent(markerReference, this.legacySpawnBeaconComponent)`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **ctor** `getComponent(ref, this.spawnReferenceComponentType)`
- **ctor** `getComponent(spawnBeaconRef, this.legacySpawnBeaconComponent)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSpawnController()`
- **ctor** `of(new ComponentType[] { spawnReferenceComponentType, this.npcComponentType })`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `refreshTimeoutCounter()`
- **ctor** `setToDespawn()`


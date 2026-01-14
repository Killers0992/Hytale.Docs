# server/spawning/local/LocalSpawnBeaconSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/local/LocalSpawnBeaconSystem.java`

## Types

### class `LocalSpawnBeaconSystem`

```java
public class LocalSpawnBeaconSystem extends RefSystem<EntityStore>
```

#### Fields

- `LocalSpawnBeacon> componentType`
- `LocalSpawnState> localSpawnStateResourceType`

#### Methods / Constructors

- **ctor** `forceTriggerControllers()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `public LocalSpawnBeaconSystem(ComponentType<EntityStore, LocalSpawnBeacon> componentType, ResourceType<EntityStore, LocalSpawnState> localSpawnStateResourceType)`
- **ctor** `log("Triggering forced rerun of local spawn controllers")`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> reference, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> reference, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_


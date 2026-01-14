# server/spawning/controllers/SpawnControllerSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/controllers/SpawnControllerSystem.java`

## Types

### class `SpawnControllerSystem`

```java
abstract class SpawnControllerSystem extends SpawnJob, T extends SpawnController<J>> /* */ extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `World world`

#### Methods / Constructors

- **method** `void createRandomSpawnJobs(@Nonnull T spawnController, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `getWorld()`
- **method** `void prepareSpawnJobGeneration(T paramT, ComponentAccessor<EntityStore> paramComponentAccessor)`  
  _abstract_
- **method** `void tickController(@Nonnull T spawnController, @Nonnull Store<EntityStore> store)`  
  _protected_


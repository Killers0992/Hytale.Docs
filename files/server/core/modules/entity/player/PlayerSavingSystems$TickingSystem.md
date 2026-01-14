# server/core/modules/entity/player/PlayerSavingSystems$TickingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerSavingSystems$TickingSystem.java`

## Types

### class `TickingSystem`

```java
public class TickingSystem extends EntityTickingSystem<EntityStore> /* */ implements RunWhenPausedSystem<EntityStore> /* */ implements RunWhenPausedSystem<EntityStore> /* */
```

#### Fields

- `PlayerSavingSystems.SaveDataResource data`
- `PlayerConfigData data`
- `PlayerSavingSystems.SaveDataResource> dataResourceType`
- `HeadRotation headRotationComponent`
- `HeadRotation> headRotationComponentType`
- `Vector3d lastSavedPosition`
- `Vector3f lastSavedRotation`
- `Player playerComponent`
- `Player> playerComponentType`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `Vector3f rotation`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `World world`

#### Methods / Constructors

- **ctor** `assign(position)`
- **ctor** `assign(rotation)`
- **ctor** `getComponent(index, this.playerComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.headRotationComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getPlayerConfigData()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.dataResourceType)`
- **ctor** `getRotation()`
- **ctor** `getWorld()`
- **ctor** `if(data.delay <= 0.0F)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `of(new ComponentType[] { playerComponentType, this.transformComponentType, this.headRotationComponentType })`
- **ctor** `registerResource(PlayerSavingSystems.SaveDataResource.class, SaveDataResource::new)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickingSystem(@Nonnull ComponentType<EntityStore, Player> playerComponentType)`


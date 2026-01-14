# server/core/modules/entity/player/PlayerSavingSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerSavingSystems.java`

## Types

### class `PlayerSavingSystems`

```java
public class PlayerSavingSystems
```

#### Fields

- `PlayerSavingSystems.SaveDataResource data`
- `PlayerConfigData data`
- `SaveDataResource data`
- `return data`
- `PlayerSavingSystems.SaveDataResource> dataResourceType`
- `float delay`  
  _private_
- `HeadRotation headRotationComponent`
- `HeadRotation> headRotationComponentType`
- `Vector3d lastSavedPosition`
- `Vector3f lastSavedRotation`
- `HytaleLogger LOGGER`  
  _final_
- `float PLAYER_SAVE_INTERVAL_SECONDS`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `Player> playerComponentType`
- `Player> playerComponentType`
- `PlayerRef playerRefComponent`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `PlayerRef> refComponentType`
- `Vector3f rotation`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `assign(position)`
- **ctor** `assign(rotation)`
- **method** `Resource<EntityStore> clone()`  
  _public_
- **ctor** `disconnect("Stopping world!")`
- **ctor** `forEnclosingClass()`
- **ctor** `getComponent(index, this.playerComponentType)`
- **ctor** `getComponent(index, this.refComponentType)`
- **ctor** `getComponent(index, this.playerComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.headRotationComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getPlayerConfigData()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.dataResourceType)`
- **ctor** `getRotation()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(data.delay <= 0.0F)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `log("Saving Players...")`
- **ctor** `log("Disconnecting Players...")`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `of(new ComponentType[] { playerComponentType, this.transformComponentType, this.headRotationComponentType })`
- **method** `void onSystemAddedToStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `registerResource(PlayerSavingSystems.SaveDataResource.class, SaveDataResource::new)`
- **method** `new SaveDataResource()`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickingSystem(@Nonnull ComponentType<EntityStore, Player> playerComponentType)`
- **method** `public WorldRemovedSystem(@Nonnull ComponentType<EntityStore, Player> playerComponentType)`

### class `WorldRemovedSystem`

```java
static class WorldRemovedSystem extends StoreSystem<EntityStore> /* */
```

#### Fields

- `Player playerComponent`
- `Player> playerComponentType`
- `PlayerRef playerRefComponent`
- `Query<EntityStore> query`  
  _final_
- `PlayerRef> refComponentType`
- `World world`

#### Methods / Constructors

- **ctor** `disconnect("Stopping world!")`
- **ctor** `getComponent(index, this.playerComponentType)`
- **ctor** `getComponent(index, this.refComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getWorld()`
- **ctor** `log("Saving Players...")`
- **ctor** `log("Disconnecting Players...")`
- **method** `void onSystemAddedToStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public WorldRemovedSystem(@Nonnull ComponentType<EntityStore, Player> playerComponentType)`

### class `TickingSystem`

```java
static class TickingSystem extends EntityTickingSystem<EntityStore> /* */ implements RunWhenPausedSystem<EntityStore> /* */ implements RunWhenPausedSystem<EntityStore> /* */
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

### class `SaveDataResource`

```java
static class SaveDataResource implements Resource<EntityStore> /* */
```

#### Fields

- `SaveDataResource data`
- `return data`
- `float delay`  
  _private_

#### Methods / Constructors

- **method** `Resource<EntityStore> clone()`  
  _public_
- **method** `new SaveDataResource()`


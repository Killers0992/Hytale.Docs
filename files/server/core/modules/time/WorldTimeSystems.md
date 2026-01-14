# server/core/modules/time/WorldTimeSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/time/WorldTimeSystems.java`

## Types

### class `WorldTimeSystems`

```java
public class WorldTimeSystems
```

#### Fields

- `World world`
- `World world`
- `WorldConfig worldConfig`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource> worldTimeResourceType`
- `WorldTimeResource> worldTimeResourceType`

#### Methods / Constructors

- **ctor** `getResource(this.worldTimeResourceType)`
- **ctor** `getResource(this.worldTimeResourceType)`
- **ctor** `getResource(this.worldTimeResourceType)`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorldConfig()`
- **method** `public Init(@Nonnull ResourceType<EntityStore, WorldTimeResource> worldTimeResourceType)`
- **ctor** `markChanged()`
- **method** `void onSystemAddedToStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, store)`
- **method** `public Ticking(@Nonnull ResourceType<EntityStore, WorldTimeResource> worldTimeResourceType)`

### class `Init`

```java
static class Init extends StoreSystem<EntityStore> /* */
```

#### Fields

- `World world`
- `World world`
- `WorldConfig worldConfig`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource> worldTimeResourceType`

#### Methods / Constructors

- **ctor** `getResource(this.worldTimeResourceType)`
- **ctor** `getResource(this.worldTimeResourceType)`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorldConfig()`
- **method** `public Init(@Nonnull ResourceType<EntityStore, WorldTimeResource> worldTimeResourceType)`
- **ctor** `markChanged()`
- **method** `void onSystemAddedToStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<EntityStore> store)`  
  _public_

### class `Ticking`

```java
static class Ticking extends TickingSystem<EntityStore> /* */
```

#### Fields

- `WorldTimeResource worldTimeResource`
- `WorldTimeResource> worldTimeResourceType`

#### Methods / Constructors

- **ctor** `getResource(this.worldTimeResourceType)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, store)`
- **method** `public Ticking(@Nonnull ResourceType<EntityStore, WorldTimeResource> worldTimeResourceType)`


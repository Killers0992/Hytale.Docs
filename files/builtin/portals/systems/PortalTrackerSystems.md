# builtin/portals/systems/PortalTrackerSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/systems/PortalTrackerSystems.java`

## Types

### class `PortalTrackerSystems`

```java
final class PortalTrackerSystems
```

#### Fields

- `Store<ChunkStore> chunkStore`
- `InstanceDataResource instanceData`
- `UpdatePortal packet`
- `UpdatePortal packet`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PortalWorld portalWorld`
- `PortalWorld portalWorld`
- `PortalWorld portalWorld`
- `Instant timeout`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `createFullPacket(world)`
- **ctor** `createUpdatePacket(world)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getTimeoutTimer()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(timeout == null)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `super(1.0F)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public UiTickingSystem()`

### class `TrackerSystem`

```java
static class TrackerSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `UpdatePortal packet`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PortalWorld portalWorld`
- `PortalWorld portalWorld`
- `World world`

#### Methods / Constructors

- **ctor** `createFullPacket(world)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getWorld()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `UiTickingSystem`

```java
static class UiTickingSystem extends DelayedEntitySystem<EntityStore>
```

#### Fields

- `Store<ChunkStore> chunkStore`
- `InstanceDataResource instanceData`
- `UpdatePortal packet`
- `PlayerRef playerRef`
- `PortalWorld portalWorld`
- `Instant timeout`
- `World world`

#### Methods / Constructors

- **ctor** `createUpdatePacket(world)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getTimeoutTimer()`
- **ctor** `getWorld()`
- **ctor** `if(timeout == null)`
- **ctor** `super(1.0F)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public UiTickingSystem()`


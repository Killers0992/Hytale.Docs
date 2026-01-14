# builtin/portals/systems/PortalTrackerSystems$UiTickingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/systems/PortalTrackerSystems$UiTickingSystem.java`

## Types

### class `UiTickingSystem`

```java
public class UiTickingSystem extends DelayedEntitySystem<EntityStore> /* */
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


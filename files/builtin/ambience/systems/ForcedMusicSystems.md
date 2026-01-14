# builtin/ambience/systems/ForcedMusicSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/ambience/systems/ForcedMusicSystems.java`

## Types

### class `ForcedMusicSystems`

```java
public class ForcedMusicSystems
```

#### Fields

- `AmbienceResource ambienceResource`
- `int desired`
- `int have`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `UpdateEnvironmentMusic pooledPacket`
- `UpdateEnvironmentMusic pooledPacket`
- `Query<EntityStore> TICK_QUERY`  
  _final_
- `AmbienceTracker tracker`
- `AmbienceTracker tracker`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getForcedMusicIndex()`
- **ctor** `getForcedMusicIndex()`
- **ctor** `getMusicPacket()`
- **ctor** `getMusicPacket()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(have == desired)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `setForcedMusicIndex(desired)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `PlayerAdded`

```java
static class PlayerAdded extends HolderSystem<EntityStore>
```

#### Fields

- `PlayerRef playerRef`
- `UpdateEnvironmentMusic pooledPacket`
- `AmbienceTracker tracker`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getMusicPacket()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `Tick`

```java
static class Tick extends EntityTickingSystem<EntityStore>
```

#### Fields

- `AmbienceResource ambienceResource`
- `int desired`
- `int have`
- `PlayerRef playerRef`
- `UpdateEnvironmentMusic pooledPacket`
- `AmbienceTracker tracker`

#### Methods / Constructors

- **ctor** `getForcedMusicIndex()`
- **ctor** `getForcedMusicIndex()`
- **ctor** `getMusicPacket()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(have == desired)`
- **ctor** `setForcedMusicIndex(desired)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_


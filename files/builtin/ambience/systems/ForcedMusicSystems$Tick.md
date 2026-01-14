# builtin/ambience/systems/ForcedMusicSystems$Tick.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/ambience/systems/ForcedMusicSystems$Tick.java`

## Types

### class `Tick`

```java
public class Tick extends EntityTickingSystem<EntityStore> /* */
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


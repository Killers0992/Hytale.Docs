# server/core/universe/world/chunk/state/TickableBlockState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/state/TickableBlockState.java`
- **Package:** `com.hypixel.hytale.server.core.universe.world.chunk.state`

## Imports

- `com.hypixel.hytale.component.ArchetypeChunk`
- `com.hypixel.hytale.component.CommandBuffer`
- `com.hypixel.hytale.component.Store`
- `com.hypixel.hytale.math.vector.Vector3i`
- `com.hypixel.hytale.server.core.universe.world.chunk.WorldChunk`
- `com.hypixel.hytale.server.core.universe.world.storage.ChunkStore`
- `javax.annotation.Nullable`

## Types

### interface `TickableBlockState`

```java
public interface TickableBlockState
```

#### Methods / Constructors

- **method** `Vector3i getBlockPosition()`
- **method** `WorldChunk getChunk()`
- **method** `Vector3i getPosition()`
- **method** `void invalidate()`
- **method** `void tick(float paramFloat, int paramInt, ArchetypeChunk<ChunkStore> paramArchetypeChunk, Store<ChunkStore> paramStore, CommandBuffer<ChunkStore> paramCommandBuffer)`


# server/core/universe/world/lighting/LightCalculation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/lighting/LightCalculation.java`
- **Package:** `com.hypixel.hytale.server.core.universe.world.lighting`

## Imports

- `com.hypixel.hytale.math.vector.Vector3i`
- `com.hypixel.hytale.server.core.asset.type.blocktype.config.BlockType`
- `com.hypixel.hytale.server.core.universe.world.chunk.WorldChunk`
- `javax.annotation.Nonnull`

## Types

### interface `LightCalculation`

```java
public interface LightCalculation
```

#### Methods / Constructors

- **method** `CalculationResult calculateLight(@Nonnull Vector3i paramVector3i)`
- **method** `void init(@Nonnull WorldChunk paramWorldChunk)`
- **method** `boolean invalidateLightAtBlock(@Nonnull WorldChunk paramWorldChunk, int paramInt1, int paramInt2, int paramInt3, @Nonnull BlockType paramBlockType, int paramInt4, int paramInt5)`
- **method** `boolean invalidateLightInChunkSections(@Nonnull WorldChunk paramWorldChunk, int paramInt1, int paramInt2)`


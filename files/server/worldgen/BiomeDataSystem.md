# server/worldgen/BiomeDataSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/BiomeDataSystem.java`

## Types

### class `BiomeDataSystem`

```java
public class BiomeDataSystem extends DelayedEntitySystem<EntityStore>
```

#### Fields

- `Biome biome`
- `ZoneDiscoveryConfig discoveryConfig`
- `ChunkGenerator generator`
- `Player playerComponent`
- `Vector3d position`
- `Ref<EntityStore> ref`
- `ZoneBiomeResult result`
- `int seed`
- `TransformComponent transformComponent`
- `World world`
- `IWorldGen worldGen`
- `WorldMapTracker worldMapTracker`
- `int x`
- `int z`
- `Zone zone`
- `WorldMapTracker.ZoneDiscoveryInfo zoneDiscoveryInfo`

#### Methods / Constructors

- **method** `public BiomeDataSystem()`
- **ctor** `discoveryConfig()`
- **ctor** `getBiome()`
- **ctor** `getGenerator()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getSeed()`
- **ctor** `getWorld()`
- **ctor** `getWorldMapTracker()`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `getZone()`
- **ctor** `getZoneBiomeResultAt(seed, x, z)`
- **ctor** `if(worldGen instanceof ChunkGenerator)`
- **ctor** `super(1.0F)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_


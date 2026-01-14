# builtin/adventure/farming/config/stages/PrefabFarmingStageData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/config/stages/PrefabFarmingStageData.java`

## Types

### class `PrefabFarmingStageData`

```java
public class PrefabFarmingStageData extends FarmingStageData
```

#### Fields

- `BlockType> assetMap`
- `Path assetPath`
- `return assetPath`
- `BlockType block`
- `BlockSection blockSection`
- `BlockType blockType`
- `BlockType> blockTypeMap`
- `double brokenParticlesRate`
- `WorldChunk chunk`
- `LocalCachedChunkAccessor chunkAccessor`
- `BuilderCodec<PrefabFarmingStageData> CODEC`  
  _static_
- `Codec<PrefabStage> CODEC`  
  _static_
- `PrefabStage[] EMPTY_ARRAY`  
  _final_
- `String[] EMPTY_REPLACE_MASK`  
  _final_
- `int expectedRotation`
- `return false`
- `return false`
- `return false`
- `return false`
- `FarmingBlock farming`
- `FarmingBlock farming`
- `int globalX`
- `int globalY`
- `int globalZ`
- `int i`
- `boolean isIntact`
- `boolean isUnobstructed`
- `boolean isUnObstructed`
- `float MAX_BROKEN_PARTICLE_RATE`  
  _final_
- `float MAX_VOLUME_PREFAB`  
  _final_
- `float MIN_BROKEN_PARTICLE_RATE`  
  _final_
- `float MIN_VOLUME_PREFAB`  
  _final_
- `PrefabFarmingStageData oldPrefab`
- `IPrefabBuffer oldPrefabBuffer`
- `String path`  
  _protected_
- `IPrefabBuffer prefab`
- `IPrefabBuffer prefabBuffer`
- `int prefabRadius`
- `PrefabRotation prefabRotation`
- `IWeightedMap<PrefabStage> prefabStages`  
  _protected_
- `FastRandom random`
- `int randomRotation`
- `double rate`
- `double rate`
- `double ratio`
- `int[] replaceMaskTagIndices`  
  _private_
- `String[] replaceMaskTags`  
  _private_
- `RotationTuple rotation`
- `ChunkSection section`
- `ChunkSection section`
- `return true`
- `return true`
- `return true`
- `double volume`
- `int weight`  
  _protected_
- `World world`
- `World world`
- `int worldBlockId`
- `BlockType worldBlockType`
- `int worldRotation`
- `int worldX`
- `int worldX`
- `int worldY`
- `int worldY`
- `int worldZ`
- `int worldZ`
- `double xLength`
- `double xLength`
- `RotationTuple yaw`
- `double yLength`
- `double zLength`
- `double zLength`

#### Methods / Constructors

- **method** `void apply(ComponentAccessor<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z, @Nullable FarmingStageData previousStage)`  
  _public_
- **ctor** `apply(commandBuffer, sectionRef, blockRef, x, y, z, previousStage)`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `canReplace(worldBlockId, assetMap)`
- **method** `boolean canReplace(int worldBlockId, BlockTypeAssetMap<String, BlockType> assetMap)`  
  _private_
- **ctor** `clamp(rate + 0.75D, 0.25D, 0.75D)`
- **method** `double computeParticlesRate(@Nonnull IPrefabBuffer prefab)`  
  _static_
- **ctor** `computeParticlesRate(prefabBuffer)`
- **ctor** `computeParticlesRate(prefab)`
- **method** `boolean doesBlockObstruct(int blockId, int worldBlockId)`  
  _private_
- **method** `new FastRandom()`
- **ctor** `for(int tagIndex : this.replaceMaskTagIndices)`
- **ctor** `for(int i = 0; i < this.replaceMaskTags.length; i++)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(worldBlockId)`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getBlock(globalX, globalY, globalZ)`
- **method** `IPrefabBuffer getCachedPrefab(int x, int y, int z, int generation)`  
  _private_
- **ctor** `getOrCreateTagIndex(this.replaceMaskTags[i])`
- **method** `IWeightedMap<PrefabStage> getPrefabStages()`  
  _public_
- **method** `Path getResolvedPath()`  
  _public_
- **ctor** `getRotation(rotation)`
- **ctor** `getRotation(x, y, z)`
- **ctor** `getRotationIndex(globalX, globalY, globalZ)`
- **method** `double getWeight()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(previousStage instanceof PrefabFarmingStageData)`
- **ctor** `if(!isIntact)`
- **ctor** `if(!isUnobstructed)`
- **ctor** `if(!isUnObstructed)`
- **method** `boolean isPrefabBlockIntact(LocalCachedChunkAccessor chunkAccessor, int worldX, int worldY, int worldZ, int blockX, int blockY, int blockZ, int blockId, int rotation, PrefabRotation prefabRotation)`  
  _static_
- **method** `boolean isPrefabIntact(IPrefabBuffer prefabBuffer, LocalCachedChunkAccessor chunkAccessor, int worldX, int worldY, int worldZ, PrefabRotation prefabRotation, FastRandom random)`  
  _static_
- **ctor** `isPrefabIntact(oldPrefabBuffer, chunkAccessor, worldX, worldY, worldZ, prefabRotation, random)`
- **ctor** `of(Rotation.VALUES[randomRotation], Rotation.None)`
- **method** `void processConfig()`  
  _private_
- **ctor** `randomInt(x, y, z, Rotation.VALUES.length)`
- **method** `void remove(ComponentAccessor<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z)`  
  _public_
- **ctor** `remove(commandBuffer, sectionRef, blockRef, x, y, z)`
- **ctor** `resolve(this.path)`
- **ctor** `resolve(this.path)`
- **ctor** `return(worldRotation == expectedRotation)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `PrefabStage`

```java
static class PrefabStage implements IWeightedElement /* */
```

#### Fields

- `Path assetPath`
- `return assetPath`
- `Codec<PrefabStage> CODEC`  
  _static_
- `PrefabStage[] EMPTY_ARRAY`  
  _final_
- `String path`  
  _protected_
- `int weight`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Path getResolvedPath()`  
  _public_
- **method** `double getWeight()`  
  _public_
- **ctor** `resolve(this.path)`
- **ctor** `resolve(this.path)`
- **method** `String toString()`  
  _public_


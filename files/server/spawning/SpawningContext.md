# server/spawning/SpawningContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/SpawningContext.java`

## Types

### class `SpawningContext`

```java
public class SpawningContext
```

#### Fields

- `int adjustedMax`
- `int adjustedMin`
- `int airHeight`  
  _public_
- `int block`
- `BlockType> BLOCK_ASSET_MAP`
- `int blockId`
- `int blockType`
- `BlockType blockType`
- `int bottom`
- `int chosenIndex`
- `CollisionResult collisionResult`  
  _final_
- `EnvironmentColumn column`
- `int currentDistance`
- `String currentModelName`
- `int currentSpawnSpanIndex`  
  _private_
- `int depth`
- `int distance`
- `int EMPTY_BLOCK`  
  _final_
- `int envId`
- `EnvironmentColumn environmentColumn`
- `int environmentIndex`  
  _private_
- `ExecutionContext executionContext`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `int FLUID_BLOCK`  
  _final_
- `int fluidId`
- `int fluidId`
- `int groundBlockId`  
  _public_
- `BlockType groundBlockType`  
  _public_
- `Fluid groundFluid`  
  _public_
- `int groundFluidId`  
  _public_
- `int groundLevel`  
  _public_
- `int groundLevel`
- `int groundLevel`
- `int groundRotation`  
  _public_
- `int hintMax`
- `int i`
- `int i`
- `int i`
- `int index`
- `int kind`
- `HytaleLogger LOGGER`  
  _final_
- `int max`
- `int max`
- `int max`
- `int min`
- `int min`
- `int min`
- `int minSpawnSpanHeight`  
  _private_
- `Model model`
- `ModelAsset modelAsset`
- `ModelAsset modelAsset`
- `String modelName`
- `Scope modifierScope`  
  _private_
- `SpawnSpan[] newSpans`
- `double pitch`  
  _public_
- `Vector3d position`  
  _final_
- `int rangeMax`
- `int rangeMin`
- `double roll`  
  _public_
- `int rotation`
- `int roundedDepth`
- `int SOLID_BLOCK`  
  _final_
- `int span`
- `ISpawnableWithModel spawnable`  
  _private_
- `Model spawnModel`  
  _private_
- `SpawnSpan spawnSpan`
- `SpawnSpan spawnSpan`
- `SpawnSpan spawnSpan`
- `SpawnSpan[] spawnSpans`  
  _private_
- `int spawnSpansUsed`  
  _private_
- `SpawnTestResult spawnTestResult`
- `return spawnTestResult`
- `return spawnTestResult`
- `SpawnSpan temp`
- `int top`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `int waterLevel`  
  _public_
- `int waterLevel`
- `int waterLevel`
- `World world`  
  _public_
- `WorldChunk worldChunk`  
  _public_
- `int xBlock`  
  _public_
- `double xSpawn`  
  _public_
- `int y`
- `double yaw`  
  _public_
- `int yBlock`  
  _public_
- `int yInt`
- `int ySpanMax`  
  _public_
- `int ySpanMin`  
  _public_
- `double ySpawn`  
  _public_
- `double ySpawn`
- `int ySpawnBlock`
- `double ySpawnHint`  
  _public_
- `double ySpawnMin`  
  _public_
- `int zBlock`  
  _public_
- `double zSpawn`  
  _public_

#### Methods / Constructors

- **ctor** `addSpawnSpan(min, span, groundLevel, waterLevel)`
- **ctor** `addSpawnSpan(min, span, groundLevel, waterLevel)`
- **method** `void addSpawnSpan(int top, int span, int groundLevel, int waterLevel)`  
  _private_
- **ctor** `adjustSpawnRangeMax(adjustedMin, max)`
- **ctor** `adjustSpawnRangeMin(y)`
- **ctor** `adjustSpawnRangeMin(min)`
- **ctor** `arraycopy(this.spawnSpans, this.currentSpawnSpanIndex + 1, this.spawnSpans, this.currentSpawnSpanIndex, this.spawnSpansUsed - this.currentSpawnSpanIndex)`
- **ctor** `arraycopy(this.spawnSpans, 0, newSpans, 0, this.spawnSpansUsed)`
- **ctor** `assign(this.xSpawn, this.ySpawn, this.zSpawn)`
- **ctor** `blockHeight(this.groundBlockType, this.groundRotation)`
- **method** `boolean canBreathe(boolean breathesInAir, boolean breathesInWater)`  
  _public_
- **method** `SpawnTestResult canSpawn(boolean testOverlapBlocks, boolean testOverlapEntities)`  
  _public_
- **method** `SpawnTestResult canSpawn()`  
  _public_
- **method** `return canSpawn(true, true)`
- **ctor** `canSpawn(this)`
- **ctor** `catch(Throwable t)`
- **ctor** `clearModel()`
- **ctor** `clearModel()`
- **method** `void clearModel()`  
  _private_
- **method** `new CollisionResult()`
- **ctor** `commonInit()`
- **ctor** `commonInit()`
- **method** `void commonInit()`  
  _private_
- **ctor** `createModifierScope(this.executionContext)`
- **ctor** `createRandomScaleModel(modelAsset)`
- **ctor** `createRandomScaleModel(modelAsset)`
- **method** `void deleteCurrentSpawnSpan()`  
  _public_
- **method** `new ExecutionContext()`
- **ctor** `fastCeil(minDepth)`
- **ctor** `floor(x)`
- **ctor** `floor(z)`
- **ctor** `floor(y)`
- **ctor** `floor(this.ySpawnMin)`
- **ctor** `for(int i = 0; i < this.spawnSpans.length; i++)`
- **ctor** `for(int i = column.indexOf(0)`
- **ctor** `for(int index = 0; index < this.spawnSpansUsed; index++)`
- **ctor** `for(int i = this.spawnSpansUsed; i < newSpans.length; i++)`
- **ctor** `forEnclosingClass()`
- **method** `int getAirHeight()`  
  _public_
- **ctor** `getAsset(modelName)`
- **ctor** `getAsset(this.groundBlockId)`
- **ctor** `getAsset(this.groundFluidId)`
- **ctor** `getAssetMap()`
- **ctor** `getBlock(this.xBlock, this.waterLevel + 1, this.zBlock)`
- **ctor** `getBlock(this.xBlock, this.groundLevel, this.zBlock)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlockType(this.xBlock, ySpawnBlock, this.zBlock)`
- **ctor** `getEnvironmentColumn(this.xBlock, this.zBlock)`
- **ctor** `getEnvironmentColumn(this.xBlock, this.zBlock)`
- **method** `ExecutionContext getExecutionContext()`  
  _public_
- **ctor** `getFluidId(this.xBlock, this.waterLevel + 1, this.zBlock)`
- **ctor** `getFluidId(this.xBlock, this.groundLevel, this.zBlock)`
- **ctor** `getFluidId(this.xBlock, ySpawnBlock, this.zBlock)`
- **method** `Model getModel()`  
  _public_
- **method** `Scope getModifierScope()`  
  _public_
- **ctor** `getRotationIndex(this.xBlock, this.groundLevel, this.zBlock)`
- **ctor** `getRotationIndex(this.xBlock, ySpawnBlock, this.zBlock)`
- **ctor** `getSpawnModelName(this.executionContext, this.modifierScope)`
- **ctor** `getValue(i)`
- **ctor** `getValueMax(i)`
- **method** `int getWaterLevel()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `if(modelName == null)`
- **ctor** `if(modelAsset != null)`
- **ctor** `if(this.spawnModel != null)`
- **ctor** `if(min >= hintMax)`
- **ctor** `if(envId == this.environmentIndex)`
- **ctor** `if(min > 320)`
- **ctor** `if(adjustedMin > max)`
- **ctor** `if(spawnSpan.top < yInt)`
- **method** `else if(spawnSpan.bottom > yInt)`
- **ctor** `if(currentDistance < distance)`
- **ctor** `if(--this.spawnSpansUsed > this.currentSpawnSpanIndex)`
- **ctor** `if(this.waterLevel != -1)`
- **ctor** `if(this.waterLevel < 319)`
- **ctor** `if(kind != -1)`
- **ctor** `if(span > this.minSpawnSpanHeight)`
- **ctor** `if(span > this.minSpawnSpanHeight)`
- **ctor** `if(groundLevel == -1)`
- **ctor** `if(waterLevel == top - 1)`
- **ctor** `if(this.spawnSpans.length <= this.spawnSpansUsed)`
- **ctor** `if(testOverlapBlocks)`
- **ctor** `if(testOverlapEntities)`
- **ctor** `if(this.spawnModel == null)`
- **method** `new IllegalStateException("minSpawnSpanHeight not set - forgot to set model or role?")`
- **method** `new IllegalStateException("SpawningContext initialized")`
- **ctor** `intersectsBlock()`
- **method** `SpawnTestResult intersectsBlock()`  
  _private_
- **ctor** `intersectsEntity()`
- **method** `SpawnTestResult intersectsEntity()`  
  _private_
- **method** `boolean isInAir(double height)`  
  _public_
- **method** `boolean isInsideSpan(double y)`  
  _public_
- **method** `return isInsideSpan(this.ySpawn)`
- **method** `return isInsideSpan(this.ySpawn)`
- **method** `boolean isInWater(float minDepth)`  
  _public_
- **method** `boolean isOnSolidGround()`  
  _public_
- **ctor** `isSpawnSpanBlock(this.xBlock, min, this.zBlock)`
- **ctor** `isSpawnSpanBlock(this.xBlock, groundLevel, this.zBlock)`
- **ctor** `isSpawnSpanBlock(this.xBlock, --groundLevel, this.zBlock)`
- **method** `int isSpawnSpanBlock(int x, int y, int z)`  
  _private_
- **method** `boolean isWaterBlock(int fluidId)`  
  _static_
- **ctor** `localCoordinate(this.xBlock)`
- **ctor** `localCoordinate(this.zBlock)`
- **ctor** `markNeedsReload()`
- **ctor** `markNeedsReload()`
- **ctor** `max(0, yHint + yRange[0])`
- **ctor** `max(0, yHint + yRange[0])`
- **ctor** `min(319, yHint + yRange[1])`
- **ctor** `min(319, yHint + yRange[1])`
- **method** `void newModel()`  
  _public_
- **method** `Vector3d newPosition()`  
  _public_
- **method** `Vector3f newRotation()`  
  _public_
- **ctor** `randomRange(0.0F, 6.2831855F)`
- **method** `void release()`  
  _public_
- **ctor** `release()`
- **method** `void releaseFull()`  
  _public_
- **ctor** `return(this.spawnSpansUsed > 0)`
- **ctor** `return(this.spawnSpansUsed > 0)`
- **ctor** `return(fluidId != 0)`
- **ctor** `return(y >= this.ySpanMin && y <= this.ySpanMax)`
- **method** `boolean selectRandomSpawnSpan()`  
  _public_
- **method** `return selectSpawnSpan(chosenIndex)`
- **method** `boolean selectSpawnSpan(int index)`  
  _private_
- **method** `boolean set(@Nonnull World world, double x, double y, double z)`  
  _public_
- **method** `void setChunk(@Nonnull WorldChunk worldChunk, int environmentIndex)`  
  _public_
- **method** `boolean setColumn(int x, int z, int yHint, @Nonnull int[] yRange)`  
  _public_
- **method** `boolean setColumn(int x, int z, int yHint, @Nonnull int[] yRange, @Nonnull SuppressionSpanHelper suppressionHelper)`  
  _public_
- **method** `void setColumn(int x, int z, @Nonnull SuppressionSpanHelper suppressionHelper)`  
  _public_
- **method** `boolean setModel(@Nullable String modelName, boolean maxScale)`  
  _private_
- **ctor** `setScope(null)`
- **method** `boolean setSpawnable(@Nonnull ISpawnableWithModel spawnable)`  
  _public_
- **method** `return setSpawnable(spawnable, false)`
- **method** `boolean setSpawnable(@Nonnull ISpawnableWithModel spawnable, boolean maxScale)`  
  _public_
- **ctor** `size()`
- **method** `public SpawningContext()`
- **method** `new SpawnSpan()`
- **method** `new SpawnSpan()`
- **ctor** `splitRangeToSpawnSpans(min, max)`
- **ctor** `splitRangeToSpawnSpans(min, max)`
- **ctor** `splitRangeToSpawnSpans(rangeMin, rangeMax)`
- **method** `void splitRangeToSpawnSpans(int min, int max)`  
  _private_
- **method** `String toString()`  
  _public_
- **method** `boolean validatePosition(int invalidMaterials)`  
  _public_
- **method** `new Vector3d()`
- **method** `new Vector3d(this.xSpawn, this.ySpawn, this.zSpawn)`
- **ctor** `while(y <= hintMax)`
- **ctor** `while(min <= max)`
- **ctor** `while(groundLevel >= 0 && blockType != -1)`

### class `SpawnSpan`

```java
static class SpawnSpan
```

#### Fields

- `int bottom`
- `int groundLevel`
- `int top`
- `int waterLevel`


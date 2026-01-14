# builtin/hytalegenerator/newsystem/stages/NBiomeDistanceStage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/stages/NBiomeDistanceStage.java`

## Types

### class `NBiomeDistanceStage`

```java
public class NBiomeDistanceStage implements NStage
```

#### Fields

- `NBufferBundle.Access.View biomeAccess`
- `NCountedPixelBuffer<BiomeType> biomeBuffer`
- `Class<NCountedPixelBuffer> biomeBufferClass`  
  _final_
- `NBufferBundle.Access.View biomeDistanceAccess`
- `Class<NSimplePixelBuffer> biomeDistanceBufferClass`  
  _final_
- `Class<BiomeDistanceEntries> biomeDistanceClass`  
  _final_
- `NParametrizedBufferType biomeDistanceOutputBufferType`  
  _final_
- `NPixelBufferView<BiomeDistanceEntries> biomeDistanceSpace`
- `NParametrizedBufferType biomeInputBufferType`  
  _final_
- `NPixelBufferView<BiomeType> biomeSpace`
- `BiomeType biomeType`
- `BiomeType biomeType`  
  _public_
- `Class<BiomeType> biomeTypeClass`  
  _final_
- `double BUFFER_DIAGONAL_VOXEL_GRID`  
  _final_
- `Vector3i bufferAtPosition_bufferGrid`
- `Bounds3i bufferBounds_voxelGrid`
- `Bounds3i bufferColumnBounds_voxelGrid`
- `NBiomeDistanceStage.BiomeDistanceEntry cachedEntry`
- `Vector3i columnPosition_voxelGrid`
- `Vector3i corner00`
- `Vector3i corner01`
- `Vector3i corner10`
- `Vector3i corner11`
- `int cornerShift`
- `BiomeDistanceCounter counter`
- `double DEFAULT_DISTANCE_TO_BIOME_EDGE`  
  _final_
- `double distance_voxelGrid`  
  _public_
- `BiomeDistanceEntries distanceEntries`
- `double distanceToBuffer_voxelGrid`
- `double distanceToColumn_voxelGrid`
- `List<NBiomeDistanceStage.BiomeDistanceEntry> entries`  
  _final_
- `List<NBiomeDistanceStage.BiomeDistanceEntry> entries`  
  _final_
- `NBiomeDistanceStage.BiomeDistanceEntry entry`
- `return false`
- `Bounds3i inputBounds_bufferGrid`  
  _final_
- `Bounds3i inputBounds_voxelGrid`
- `int maxDistance_bufferGrid`  
  _final_
- `double maxDistance_voxelGrid`  
  _final_
- `double ORIGIN_REACH`  
  _final_
- `Vector3i position_bufferGrid`
- `Vector3i position_voxelGrid`
- `Bounds3i scanBounds_bufferGrid`
- `Bounds3i scanBounds_voxelGrid`
- `double smallestDistance`
- `return smallestDistance`
- `String stageName`  
  _final_
- `return true`
- `return true`
- `List<BiomeType> uniqueBiomeTypes`

#### Methods / Constructors

- **ctor** `accountFor(biomeType, distanceToColumn_voxelGrid)`
- **method** `void accountFor(@Nonnull BiomeType biomeType, double distance_voxelGrid)`
- **ctor** `add(entry)`
- **method** `boolean allBiomesAreCountedAndFarther(@Nonnull BiomeDistanceCounter counter, @Nonnull List<BiomeType> uniqueBiomes, double distanceToBuffer_voxelGrid)`  
  _static_
- **method** `new BiomeDistanceCounter()`
- **ctor** `BiomeDistanceCounter()`
- **method** `new BiomeDistanceEntries(counter.entries)`
- **method** `public BiomeDistanceEntries(@Nonnull List<NBiomeDistanceStage.BiomeDistanceEntry> entries)`
- **ctor** `BiomeDistanceEntry()`
- **ctor** `buffer()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `createBufferBoundsInclusive_fromVoxelBounds(inputBounds_voxelGrid)`
- **ctor** `createBufferBoundsInclusive_fromVoxelBounds(scanBounds_voxelGrid)`
- **ctor** `createColumnBounds_voxelGrid(position_bufferGrid, 0, 1)`
- **ctor** `createDistanceTracker(biomeAccess, biomeSpace, position_voxelGrid)`
- **method** `BiomeDistanceEntries createDistanceTracker(@Nonnull NBufferBundle.Access.View biomeAccess, @Nonnull NPixelBufferView<BiomeType> biomeSpace, @Nonnull Vector3i targetPosition_voxelGrid)`  
  _private_
- **ctor** `distance(columnPosition_voxelGrid.x, columnPosition_voxelGrid.z, targetPosition_voxelGrid.x, targetPosition_voxelGrid.z)`
- **ctor** `distanceTo(corner00)`
- **ctor** `distanceTo(corner01)`
- **ctor** `distanceTo(corner10)`
- **ctor** `distanceTo(corner11)`
- **ctor** `distanceToBuffer_voxelGrid(targetPosition_voxelGrid, position_bufferGrid)`
- **method** `double distanceToBuffer_voxelGrid(@Nonnull Vector3i position_voxelGrid, @Nonnull Vector3i position_bufferGrid)`  
  _static_
- **method** `double distanceToClosestOtherBiome(@Nonnull BiomeType thisBiome)`  
  _public_
- **ctor** `for(position_voxelGrid.x = biomeDistanceSpace.minX()`
- **ctor** `for(position_voxelGrid.z = biomeDistanceSpace.minZ()`
- **ctor** `for(position_bufferGrid.x = scanBounds_bufferGrid.min.x; position_bufferGrid.x < scanBounds_bufferGrid.max.x; position_bufferGrid.x++)`
- **ctor** `for(position_bufferGrid.z = scanBounds_bufferGrid.min.z; position_bufferGrid.z < scanBounds_bufferGrid.max.z; position_bufferGrid.z++)`
- **ctor** `for(columnPosition_voxelGrid.x = bufferBounds_voxelGrid.min.x; columnPosition_voxelGrid.x < bufferBounds_voxelGrid.max.x; columnPosition_voxelGrid.x++)`
- **ctor** `for(columnPosition_voxelGrid.z = bufferBounds_voxelGrid.min.z; columnPosition_voxelGrid.z < bufferBounds_voxelGrid.max.z; columnPosition_voxelGrid.z++)`
- **ctor** `for(BiomeType biomeType : uniqueBiomes)`
- **ctor** `for(NBiomeDistanceStage.BiomeDistanceEntry entry : this.entries)`
- **ctor** `for(NBiomeDistanceStage.BiomeDistanceEntry entry : this.entries)`
- **ctor** `for(NBiomeDistanceStage.BiomeDistanceEntry biomeDistanceEntry : this.entries)`
- **ctor** `get(this.biomeInputBufferType)`
- **ctor** `get(this.biomeDistanceOutputBufferType)`
- **ctor** `getContent(columnPosition_voxelGrid)`
- **method** `Bounds3i> getInputTypesAndBounds_bufferGrid()`
- **method** `String getName()`  
  _public_
- **method** `List<NBufferType> getOutputTypes()`  
  _public_
- **ctor** `getUniqueEntries()`
- **ctor** `if(distanceToBuffer_voxelGrid <= this.maxDistance_voxelGrid)`
- **ctor** `if(bufferAtPosition_bufferGrid.x == position_bufferGrid.x && bufferAtPosition_bufferGrid.z == position_bufferGrid.z)`
- **ctor** `if(position_voxelGrid.x >= corner00.x && position_voxelGrid.x <= corner00.x + cornerShift)`
- **ctor** `if(position_voxelGrid.z >= corner00.z && position_voxelGrid.z <= corner00.z + cornerShift)`
- **ctor** `if(position_voxelGrid.x < corner00.x && position_voxelGrid.z < corner00.z)`
- **ctor** `if(position_voxelGrid.x < corner01.x && position_voxelGrid.z > corner01.z)`
- **ctor** `if(position_voxelGrid.x > corner10.x && position_voxelGrid.z < corner10.z)`
- **ctor** `if(entry.biomeType == biomeType)`
- **ctor** `if(this.cachedEntry != null && this.cachedEntry.biomeType == biomeType)`
- **ctor** `if(this.cachedEntry.distance_voxelGrid <= distance_voxelGrid)`
- **ctor** `if(biomeDistanceEntry.biomeType == biomeType)`
- **ctor** `if(biomeDistanceEntry.distance_voxelGrid <= distance_voxelGrid)`
- **method** `boolean isCloserThanCounted(@Nonnull BiomeType biomeType, double distance_voxelGrid)`
- **ctor** `isEmpty()`
- **ctor** `max(distanceToBuffer_voxelGrid - 1.0D, 0.0D)`
- **ctor** `max(distanceToColumn_voxelGrid - 1.0D, 0.0D)`
- **ctor** `maxX()`
- **ctor** `maxZ()`
- **ctor** `min(smallestDistance, entry.distance_voxelGrid)`
- **method** `public NBiomeDistanceStage(@Nonnull String stageName, @Nonnull NParametrizedBufferType biomeInputBufferType, @Nonnull NParametrizedBufferType biomeDistanceOutputBufferType, double maxDistance_voxelGrid)`
- **method** `new NPixelBufferView(biomeAccess, biomeTypeClass)`
- **method** `new NPixelBufferView(biomeDistanceAccess, biomeDistanceClass)`
- **ctor** `of(this.biomeInputBufferType, this.inputBounds_bufferGrid)`
- **ctor** `of(this.biomeDistanceOutputBufferType)`
- **ctor** `offset(targetPosition_voxelGrid)`
- **ctor** `return(distance_voxelGrid < entry.distance_voxelGrid)`
- **method** `void run(@Nonnull NStage.Context context)`  
  _public_
- **ctor** `set(distanceEntries, position_voxelGrid)`
- **ctor** `setBoundsYToWorldHeight_bufferGrid(this.inputBounds_bufferGrid)`
- **ctor** `stack(bufferColumnBounds_voxelGrid)`
- **ctor** `toBufferGrid_fromVoxelGrid(bufferAtPosition_bufferGrid)`
- **ctor** `toVoxelGrid_fromBufferGrid(corner00)`
- **method** `new Vector3i()`
- **method** `new Vector3i()`
- **method** `new Vector3i()`
- **method** `new Vector3i(corner00)`
- **method** `new Vector3i(corner00)`
- **method** `new Vector3i(corner10.x, 0, corner01.z)`

### class `BiomeDistanceEntry`

```java
static class BiomeDistanceEntry
```

#### Fields

- `BiomeType biomeType`  
  _public_
- `double distance_voxelGrid`  
  _public_

### class `BiomeDistanceEntries`

```java
static class BiomeDistanceEntries
```

#### Fields

- `List<NBiomeDistanceStage.BiomeDistanceEntry> entries`  
  _final_
- `double smallestDistance`
- `return smallestDistance`

#### Methods / Constructors

- **method** `public BiomeDistanceEntries(@Nonnull List<NBiomeDistanceStage.BiomeDistanceEntry> entries)`
- **method** `double distanceToClosestOtherBiome(@Nonnull BiomeType thisBiome)`  
  _public_
- **ctor** `for(NBiomeDistanceStage.BiomeDistanceEntry entry : this.entries)`
- **ctor** `min(smallestDistance, entry.distance_voxelGrid)`

### class `BiomeDistanceCounter`

```java
static class BiomeDistanceCounter
```

#### Fields

- `NBiomeDistanceStage.BiomeDistanceEntry cachedEntry`
- `List<NBiomeDistanceStage.BiomeDistanceEntry> entries`  
  _final_
- `NBiomeDistanceStage.BiomeDistanceEntry entry`
- `return true`

#### Methods / Constructors

- **method** `void accountFor(@Nonnull BiomeType biomeType, double distance_voxelGrid)`
- **ctor** `add(entry)`
- **ctor** `BiomeDistanceCounter()`
- **ctor** `BiomeDistanceEntry()`
- **ctor** `for(NBiomeDistanceStage.BiomeDistanceEntry entry : this.entries)`
- **ctor** `for(NBiomeDistanceStage.BiomeDistanceEntry biomeDistanceEntry : this.entries)`
- **ctor** `if(entry.biomeType == biomeType)`
- **ctor** `if(this.cachedEntry != null && this.cachedEntry.biomeType == biomeType)`
- **ctor** `if(this.cachedEntry.distance_voxelGrid <= distance_voxelGrid)`
- **ctor** `if(biomeDistanceEntry.biomeType == biomeType)`
- **ctor** `if(biomeDistanceEntry.distance_voxelGrid <= distance_voxelGrid)`
- **method** `boolean isCloserThanCounted(@Nonnull BiomeType biomeType, double distance_voxelGrid)`
- **ctor** `return(distance_voxelGrid < entry.distance_voxelGrid)`


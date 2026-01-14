# builtin/hytalegenerator/newsystem/stages/NPropStage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/stages/NPropStage.java`

## Types

### class `NPropStage`

```java
public class NPropStage implements NStage
```

#### Fields

- `Bounds3i absoluteOutputBounds_voxelGrid`
- `BiomeType biome`
- `NBufferBundle.Access.View biomeAccess`
- `BiomeType biomeAtPosition`
- `Class<NCountedPixelBuffer> biomeBufferClass`  
  _final_
- `NBufferBundle.Access.View biomeDistanceAccess`
- `Class<NSimplePixelBuffer> biomeDistanceBufferClass`  
  _final_
- `Class<NBiomeDistanceStage.BiomeDistanceEntries> biomeDistanceClass`  
  _final_
- `NParametrizedBufferType biomeDistanceInputBufferType`  
  _final_
- `NPixelBufferView<NBiomeDistanceStage.BiomeDistanceEntries> biomeDistanceSpace`
- `NParametrizedBufferType biomeInputBufferType`  
  _final_
- `NPixelBufferView<BiomeType> biomeInputSpace`
- `HashSet<BiomeType> biomesInBuffer`
- `Class<BiomeType> biomeTypeClass`  
  _final_
- `double DEFAULT_BACKGROUND_DENSITY`  
  _final_
- `double distanceToBiomeEdge`
- `Class<NEntityBuffer> entityBufferClass`  
  _final_
- `NBufferBundle.Access.View entityInputAccess`
- `NBufferType entityInputBufferType`  
  _final_
- `assert entityInputBufferType`
- `NEntityBufferView entityInputSpace`
- `NBufferBundle.Access.View entityOutputAccess`
- `NBufferType entityOutputBufferType`  
  _final_
- `NEntityBufferView entityOutputSpace`
- `BiomeType> entry`
- `Bounds3i inputBounds_bufferGrid`  
  _final_
- `Bounds3i inputBounds_voxelGrid`  
  _final_
- `BiomeType>> iterator`
- `Bounds3i localInputBounds_voxelGrid`
- `Bounds3d localInputBoundsDouble_voxelGrid`
- `Bounds3i localOutputBounds_voxelGrid`
- `Bounds3i> map`
- `return map`
- `Class<NVoxelBuffer> materialBufferClass`  
  _final_
- `MaterialCache materialCache`  
  _final_
- `Class<Material> materialClass`  
  _final_
- `NBufferBundle.Access.View materialInputAccess`
- `NParametrizedBufferType materialInputBufferType`  
  _final_
- `NVoxelBufferView<Material> materialInputSpace`
- `NBufferBundle.Access.View materialOutputAccess`
- `NParametrizedBufferType materialOutputBufferType`  
  _final_
- `NVoxelBufferView<Material> materialOutputSpace`
- `Vector3i position2d_voxelGrid`
- `Vector3i positionInt_voxelGrid`
- `PositionProvider positionProvider`
- `Consumer<Vector3d> positionsConsumer`
- `PositionProvider.Context positionsContext`
- `Prop prop`
- `Prop.Context propContext`
- `PropField propField`
- `BiomeType> propFieldBiomeMap`
- `Bounds3i propWriteBounds`
- `Vector3i range`
- `Vector3i readRange_voxelGrid`
- `int runtimeIndex`  
  _final_
- `ScanResult scanResult`
- `String stageName`  
  _final_
- `Vector3i writeRange_voxelGrid`
- `int x`
- `int z`

#### Methods / Constructors

- **method** `new Bounds3i()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `Context(localInputBoundsDouble_voxelGrid.min, localInputBoundsDouble_voxelGrid.max, positionsConsumer, null, context.workerId)`
- **ctor** `copyFrom(materialInputSpace)`
- **ctor** `copyFrom(entityInputSpace)`
- **ctor** `createBufferBoundsInclusive_fromVoxelBounds(this.inputBounds_voxelGrid)`
- **ctor** `distanceToClosestOtherBiome(biomeAtPosition)`
- **ctor** `encompass(range)`
- **ctor** `for(BiomeType biome : expectedBiomes)`
- **ctor** `for(int x = localInputBounds_voxelGrid.min.x; x < localInputBounds_voxelGrid.max.x; x++)`
- **ctor** `for(int z = localInputBounds_voxelGrid.min.z; z < localInputBounds_voxelGrid.max.z; z++)`
- **ctor** `for(BiomeType biome : biomesInBuffer)`
- **ctor** `get(this.biomeInputBufferType)`
- **ctor** `get(this.biomeDistanceInputBufferType)`
- **ctor** `get(this.materialInputBufferType)`
- **ctor** `get(this.materialOutputBufferType)`
- **ctor** `get(this.entityOutputBufferType)`
- **ctor** `get(this.entityInputBufferType)`
- **ctor** `getBounds()`
- **ctor** `getContent(positionInt_voxelGrid.x, 0, positionInt_voxelGrid.z)`
- **method** `Bounds3i> getInputTypesAndBounds_bufferGrid()`
- **ctor** `getKey()`
- **method** `String getName()`  
  _public_
- **method** `List<NBufferType> getOutputTypes()`  
  _public_
- **ctor** `getPositionProvider()`
- **ctor** `getReadRange()`
- **ctor** `getValue()`
- **ctor** `getWriteRange()`
- **ctor** `hasNext()`
- **ctor** `if(this.entityInputBufferType != null)`
- **ctor** `if(biomeAtPosition != biome)`
- **ctor** `if(this.entityInputBufferType != null)`
- **ctor** `isValidType(biomeBufferClass, biomeTypeClass)`
- **ctor** `isValidType(biomeDistanceBufferClass, biomeDistanceClass)`
- **ctor** `isValidType(materialBufferClass, materialClass)`
- **ctor** `isValidType(entityBufferClass)`
- **ctor** `isValidType(materialBufferClass, materialClass)`
- **ctor** `isValidType(entityBufferClass)`
- **ctor** `iterator()`
- **method** `new NEntityBufferView(entityOutputAccess)`
- **method** `new NEntityBufferView(entityInputAccess)`
- **ctor** `next()`
- **method** `new NPixelBufferView(biomeAccess, biomeTypeClass)`
- **method** `new NPixelBufferView(biomeDistanceAccess, biomeDistanceClass)`
- **method** `public NPropStage(@Nonnull String stageName, @Nonnull NParametrizedBufferType biomeInputBufferType, @Nonnull NParametrizedBufferType biomeDistanceInputBufferType, @Nonnull NParametrizedBufferType materialInputBufferType, @Nullable NBufferType entityInputBufferType, @Nonnull NParametrizedBufferType materialOutputBufferType, @Nonnull NBufferType entityOutputBufferType, @Nonnull MaterialCache materialCache, @Nonnull List<BiomeType> expectedBiomes, int runtimeIndex)`
- **method** `new NVoxelBufferView(materialInputAccess, materialClass)`
- **method** `new NVoxelBufferView(materialOutputAccess, materialClass)`
- **ctor** `of(this.materialOutputBufferType, this.entityOutputBufferType)`
- **ctor** `offset(localOutputBounds_voxelGrid.min)`
- **ctor** `offset(positionInt_voxelGrid)`
- **ctor** `place(propContext)`
- **ctor** `positionsIn(positionsContext)`
- **ctor** `propAt(position, context.workerId, distanceToBiomeEdge)`
- **ctor** `put(propField, biome)`
- **ctor** `put(this.biomeInputBufferType, this.inputBounds_bufferGrid)`
- **ctor** `put(this.biomeDistanceInputBufferType, this.inputBounds_bufferGrid)`
- **ctor** `put(this.materialInputBufferType, this.inputBounds_bufferGrid)`
- **ctor** `put(this.entityInputBufferType, this.inputBounds_bufferGrid)`
- **method** `void run(@Nonnull NStage.Context context)`  
  _public_
- **ctor** `scale(-1)`
- **ctor** `setBoundsYToWorldHeight_bufferGrid(this.inputBounds_bufferGrid)`
- **ctor** `setY(0)`
- **ctor** `stack(absoluteOutputBounds_voxelGrid)`
- **ctor** `toBounds3d()`
- **ctor** `toVector3i()`
- **method** `new Vector3i()`


# builtin/hytalegenerator/newsystem/stages/NTintStage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/stages/NTintStage.java`

## Types

### class `NTintStage`

```java
public class NTintStage implements NStage
```

#### Fields

- `BiomeType biome`
- `NBufferBundle.Access.View biomeAccess`
- `Class<NCountedPixelBuffer> biomeBufferClass`  
  _final_
- `NParametrizedBufferType biomeInputBufferType`  
  _final_
- `NPixelBufferView<BiomeType> biomeSpace`
- `Class<BiomeType> biomeTypeClass`  
  _final_
- `Bounds3i inputBounds_bufferGrid`  
  _final_
- `Bounds3i outputBounds_voxelGrid`
- `Vector3i position_voxelGrid`
- `String stageName`  
  _final_
- `NBufferBundle.Access.View tintAccess`
- `Class<NSimplePixelBuffer> tintBufferClass`  
  _final_
- `Class<Integer> tintClass`  
  _final_
- `TintProvider.Context tintContext`
- `NParametrizedBufferType tintOutputBufferType`  
  _final_
- `TintProvider tintProvider`
- `TintProvider.Result tintResult`
- `NPixelBufferView<Integer> tintSpace`

#### Methods / Constructors

- **ctor** `Context(position_voxelGrid, context.workerId)`
- **ctor** `createUnitBounds3i(Vector3i.ZERO)`
- **ctor** `for(position_voxelGrid.x = outputBounds_voxelGrid.min.x; position_voxelGrid.x < outputBounds_voxelGrid.max.x; position_voxelGrid.x++)`
- **ctor** `for(position_voxelGrid.z = outputBounds_voxelGrid.min.z; position_voxelGrid.z < outputBounds_voxelGrid.max.z; position_voxelGrid.z++)`
- **ctor** `get(this.biomeInputBufferType)`
- **ctor** `get(this.tintOutputBufferType)`
- **ctor** `getBounds()`
- **ctor** `getContent(position_voxelGrid.x, 0, position_voxelGrid.z)`
- **method** `Bounds3i> getInputTypesAndBounds_bufferGrid()`
- **method** `String getName()`  
  _public_
- **method** `List<NBufferType> getOutputTypes()`  
  _public_
- **ctor** `getTintProvider()`
- **ctor** `getValue(tintContext)`
- **ctor** `if(!tintResult.hasValue)`
- **ctor** `isValidType(biomeBufferClass, biomeTypeClass)`
- **ctor** `isValidType(tintBufferClass, tintClass)`
- **method** `new NPixelBufferView(biomeAccess, biomeTypeClass)`
- **method** `new NPixelBufferView(tintAccess, tintClass)`
- **method** `public NTintStage(@Nonnull String stageName, @Nonnull NParametrizedBufferType biomeInputBufferType, @Nonnull NParametrizedBufferType tintOutputBufferType)`
- **ctor** `of(this.biomeInputBufferType, this.inputBounds_bufferGrid)`
- **ctor** `of(this.tintOutputBufferType)`
- **method** `void run(@Nonnull NStage.Context context)`  
  _public_
- **ctor** `setY(0)`
- **method** `new Vector3i(outputBounds_voxelGrid.min)`


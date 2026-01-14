# builtin/hytalegenerator/newsystem/stages/NEnvironmentStage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/stages/NEnvironmentStage.java`

## Types

### class `NEnvironmentStage`

```java
public class NEnvironmentStage implements NStage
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
- `int environment`
- `NBufferBundle.Access.View environmentAccess`
- `Class<NVoxelBuffer> environmentBufferClass`  
  _final_
- `Class<Integer> environmentClass`  
  _final_
- `NParametrizedBufferType environmentOutputBufferType`  
  _final_
- `EnvironmentProvider environmentProvider`
- `NVoxelBufferView<Integer> environmentSpace`
- `Bounds3i inputBounds_bufferGrid`  
  _final_
- `Bounds3i outputBounds_voxelGrid`
- `Vector3i position_voxelGrid`
- `String stageName`  
  _final_
- `EnvironmentProvider.Context tintContext`

#### Methods / Constructors

- **ctor** `Context(position_voxelGrid, context.workerId)`
- **ctor** `createUnitBounds3i(Vector3i.ZERO)`
- **ctor** `for(position_voxelGrid.x = outputBounds_voxelGrid.min.x; position_voxelGrid.x < outputBounds_voxelGrid.max.x; position_voxelGrid.x++)`
- **ctor** `for(position_voxelGrid.z = outputBounds_voxelGrid.min.z; position_voxelGrid.z < outputBounds_voxelGrid.max.z; position_voxelGrid.z++)`
- **ctor** `for(position_voxelGrid.y = outputBounds_voxelGrid.min.y; position_voxelGrid.y < outputBounds_voxelGrid.max.y; position_voxelGrid.y++)`
- **ctor** `get(this.biomeInputBufferType)`
- **ctor** `get(this.environmentOutputBufferType)`
- **ctor** `getBounds()`
- **ctor** `getContent(position_voxelGrid.x, 0, position_voxelGrid.z)`
- **ctor** `getEnvironmentProvider()`
- **method** `Bounds3i> getInputTypesAndBounds_bufferGrid()`
- **method** `String getName()`  
  _public_
- **method** `List<NBufferType> getOutputTypes()`  
  _public_
- **ctor** `getValue(tintContext)`
- **ctor** `isValidType(biomeBufferClass, biomeTypeClass)`
- **ctor** `isValidType(environmentBufferClass, environmentClass)`
- **method** `public NEnvironmentStage(@Nonnull String stageName, @Nonnull NParametrizedBufferType biomeInputBufferType, @Nonnull NParametrizedBufferType environmentOutputBufferType)`
- **method** `new NPixelBufferView(biomeAccess, biomeTypeClass)`
- **method** `new NVoxelBufferView(environmentAccess, environmentClass)`
- **ctor** `of(this.biomeInputBufferType, this.inputBounds_bufferGrid)`
- **ctor** `of(this.environmentOutputBufferType)`
- **method** `void run(@Nonnull NStage.Context context)`  
  _public_
- **method** `new Vector3i(outputBounds_voxelGrid.min)`


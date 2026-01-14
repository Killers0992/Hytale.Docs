# builtin/hytalegenerator/newsystem/stages/NTestPropStage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/stages/NTestPropStage.java`

## Types

### class `NTestPropStage`

```java
public class NTestPropStage implements NStage /* */
```

#### Fields

- `SolidMaterial anchor`
- `SolidMaterial anchorMaterial`  
  _final_
- `Class<NVoxelBuffer> bufferClass`  
  _final_
- `int CONTEXT_DEPENDENCY_RANGE_BUFFER_GRID`  
  _final_
- `SolidMaterial floor`
- `SolidMaterial floorMaterial`  
  _final_
- `int height`
- `int i`
- `NBufferBundle.Access.View inputAccess`
- `Bounds3i inputBounds_bufferGrid`  
  _final_
- `NParametrizedBufferType inputBufferType`  
  _final_
- `NVoxelBufferView<SolidMaterial> inputView`
- `instanceof NParametrizedBufferType`
- `instanceof NParametrizedBufferType`
- `NBufferBundle.Access.View outputAccess`
- `NParametrizedBufferType outputBufferType`  
  _final_
- `NVoxelBufferView<SolidMaterial> outputView`
- `Vector3i placePosition`
- `SolidMaterial propMaterial`  
  _final_
- `Random rand`
- `Vector3i scanPosition`
- `Class<SolidMaterial> solidMaterialClass`  
  _final_

#### Methods / Constructors

- **ctor** `clone()`
- **ctor** `copyFrom(inputView)`
- **ctor** `for(int i = 0; i < 5; i++)`
- **ctor** `get(this.inputBufferType)`
- **ctor** `get(this.outputBufferType)`
- **ctor** `getContent(scanPosition)`
- **method** `Bounds3i> getInputTypesAndBounds_bufferGrid()`
- **method** `String getName()`  
  _public_
- **method** `List<NBufferType> getOutputTypes()`  
  _public_
- **ctor** `isValidType(bufferClass, solidMaterialClass)`
- **method** `public NTestPropStage(@Nonnull NBufferType inputBufferType, @Nonnull NBufferType outputBufferType, @Nonnull SolidMaterial floorMaterial, @Nonnull SolidMaterial anchorMaterial, @Nonnull SolidMaterial propMaterial)`
- **method** `new NVoxelBufferView(inputAccess, solidMaterialClass)`
- **method** `new NVoxelBufferView(outputAccess, solidMaterialClass)`
- **ctor** `of(this.outputBufferType)`
- **ctor** `placeProp(scanPosition, outputView)`
- **method** `void placeProp(@Nonnull Vector3i position, @Nonnull NVoxelBufferView<SolidMaterial> view)`  
  _private_
- **method** `void run(@Nonnull NStage.Context context)`  
  _public_
- **ctor** `set(this.propMaterial, placePosition)`
- **method** `new Vector3i(0, 316, 0)`


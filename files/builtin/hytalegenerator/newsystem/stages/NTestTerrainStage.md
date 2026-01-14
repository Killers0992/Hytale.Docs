# builtin/hytalegenerator/newsystem/stages/NTestTerrainStage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/stages/NTestTerrainStage.java`

## Types

### class `NTestTerrainStage`

```java
public class NTestTerrainStage implements NStage
```

#### Fields

- `NBufferBundle.Access.View access`
- `Class<NVoxelBuffer> bufferClass`  
  _final_
- `SolidMaterial empty`  
  _final_
- `SolidMaterial ground`  
  _final_
- `NVoxelBufferView<SolidMaterial> materialBuffer`
- `SimplexNoise noise`
- `Vector3d noisePosition`
- `double noiseValue`
- `instanceof NParametrizedBufferType`
- `NParametrizedBufferType outputBufferType`  
  _final_
- `Vector3i position`
- `Class<SolidMaterial> solidMaterialClass`  
  _final_

#### Methods / Constructors

- **ctor** `for(position.x = materialBuffer.minX()`
- **ctor** `for(position.z = materialBuffer.minZ()`
- **ctor** `for(position.y = materialBuffer.minY()`
- **ctor** `get(this.outputBufferType)`
- **ctor** `get(1, 0, noisePosition.x, noisePosition.y, noisePosition.z)`
- **method** `Bounds3i> getInputTypesAndBounds_bufferGrid()`
- **method** `String getName()`  
  _public_
- **method** `List<NBufferType> getOutputTypes()`  
  _public_
- **ctor** `isValidType(bufferClass, solidMaterialClass)`
- **ctor** `maxX()`
- **ctor** `maxY()`
- **ctor** `maxZ()`
- **method** `public NTestTerrainStage(@Nonnull NBufferType outputBufferType, @Nonnull SolidMaterial groundMaterial, @Nonnull SolidMaterial emptyMaterial)`
- **method** `new NVoxelBufferView(access, solidMaterialClass)`
- **ctor** `of()`
- **ctor** `of(this.outputBufferType)`
- **method** `void run(@Nonnull NStage.Context context)`  
  _public_
- **ctor** `scale(0.05D)`
- **ctor** `set(this.ground, position)`
- **ctor** `set(this.empty, position)`
- **ctor** `toVector3d()`
- **method** `new Vector3i()`


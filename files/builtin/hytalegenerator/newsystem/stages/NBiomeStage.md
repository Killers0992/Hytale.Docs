# builtin/hytalegenerator/newsystem/stages/NBiomeStage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/stages/NBiomeStage.java`

## Types

### class `NBiomeStage`

```java
public class NBiomeStage implements NStage
```

#### Fields

- `BiomeType biome`
- `NBufferBundle.Access.View biomeAccess`
- `BiCarta<BiomeType> biomeCarta`  
  _private_
- `NParametrizedBufferType biomeOutputBufferType`  
  _final_
- `NPixelBufferView<BiomeType> biomeSpace`
- `Class<BiomeType> biomeTypeClass`  
  _final_
- `Class<NCountedPixelBuffer> bufferClass`  
  _final_
- `String stageName`  
  _final_
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `apply(x, z, context.workerId)`
- **ctor** `for(int x = biomeSpace.minX()`
- **ctor** `for(int z = biomeSpace.minZ()`
- **ctor** `get(this.biomeOutputBufferType)`
- **method** `Bounds3i> getInputTypesAndBounds_bufferGrid()`
- **method** `String getName()`  
  _public_
- **method** `List<NBufferType> getOutputTypes()`  
  _public_
- **ctor** `maxX()`
- **ctor** `maxZ()`
- **method** `public NBiomeStage(@Nonnull String stageName, @Nonnull NParametrizedBufferType biomeOutputBufferType, @Nonnull BiCarta<BiomeType> biomeCarta)`
- **method** `new NPixelBufferView(biomeAccess, biomeTypeClass)`
- **ctor** `of()`
- **ctor** `of(this.biomeOutputBufferType)`
- **method** `void run(@Nonnull NStage.Context context)`  
  _public_
- **ctor** `set(biome, x, 0, z)`


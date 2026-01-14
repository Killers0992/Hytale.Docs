# builtin/hytalegenerator/assets/density/PipelineDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/PipelineDensityAsset.java`

## Types

### class `PipelineDensityAsset`

```java
public class PipelineDensityAsset extends DensityAsset
```

#### Fields

- `BuilderCodec<PipelineDensityAsset> CODEC`  
  _final_
- `DensityAsset[] EMPTY_INPUTS`  
  _final_
- `int i`
- `Density[] nextInputs`
- `Density node`
- `DensityAsset[] pipeline`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Density build(@Nonnull DensityAsset.Argument argument)`  
  _public_
- **ctor** `build(argument)`
- **method** `return buildFirstInput(argument)`
- **ctor** `buildWithInputs(argument, nextInputs)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUpInputs()`
- **method** `new ConstantValueDensity(0.0D)`
- **ctor** `for(int i = 1; i < this.pipeline.length; i++)`
- **ctor** `if(this.pipeline.length == 0)`


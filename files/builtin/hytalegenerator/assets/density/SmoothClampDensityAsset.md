# builtin/hytalegenerator/assets/density/SmoothClampDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/SmoothClampDensityAsset.java`

## Types

### class `SmoothClampDensityAsset`

```java
public class SmoothClampDensityAsset extends DensityAsset /* */
```

#### Fields

- `BuilderCodec<SmoothClampDensityAsset> CODEC`  
  _final_
- `double max`
- `double min`
- `double range`  
  _private_
- `double wallA`  
  _private_
- `double wallB`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Density build(@Nonnull DensityAsset.Argument argument)`  
  _public_
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUpInputs()`
- **method** `new ConstantValueDensity(0.0D)`
- **ctor** `if(this.range == 0.0D)`
- **ctor** `max(this.wallA, this.wallB)`
- **ctor** `min(this.wallA, this.wallB)`


# builtin/hytalegenerator/assets/curves/SmoothClampCurveAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/curves/SmoothClampCurveAsset.java`

## Types

### class `SmoothClampCurveAsset`

```java
public class SmoothClampCurveAsset extends CurveAsset /* */
```

#### Fields

- `BuilderCodec<SmoothClampCurveAsset> CODEC`  
  _final_
- `CurveAsset curveAsset`  
  _private_
- `double defaultValue`
- `> defaultValue`
- `Double2DoubleFunction inputCurve`
- `double max`
- `double min`
- `double range`  
  _private_
- `double smoothedMax`
- `double smoothedMin`
- `double value`
- `double wallA`  
  _private_
- `double wallB`  
  _private_

#### Methods / Constructors

- **ctor** `applyAsDouble(in)`
- **ctor** `build()`
- **method** `Double2DoubleFunction build()`  
  _public_
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantCurveAsset()`
- **ctor** `if(this.curveAsset == null)`
- **ctor** `if(this.range == 0.0D)`
- **ctor** `max(this.wallA, this.wallB)`
- **ctor** `min(this.wallA, this.wallB)`
- **ctor** `smoothMax(this.range, min, value)`
- **ctor** `smoothMin(this.range, max, value)`


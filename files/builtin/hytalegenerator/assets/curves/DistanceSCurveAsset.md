# builtin/hytalegenerator/assets/curves/DistanceSCurveAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/curves/DistanceSCurveAsset.java`

## Types

### class `DistanceSCurveAsset`

```java
public class DistanceSCurveAsset extends CurveAsset /* */
```

#### Fields

- `BuilderCodec<DistanceSCurveAsset> CODEC`  
  _final_
- `double exponentA`  
  _private_
- `double exponentB`  
  _private_
- `Double2DoubleFunction functionA`
- `Double2DoubleFunction functionB`
- `double positionA`
- `double positionB`
- `double range`  
  _private_
- `double transition`  
  _private_
- `double transitionDistance`
- `double transitionSmooth`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Double2DoubleFunction build()`  
  _public_
- **method** `void cleanUp()`  
  _public_
- **method** `new InterpolatedCurve(positionA, positionB, this.transitionSmooth, functionA, functionB)`
- **ctor** `pow(in, this.exponentA)`
- **ctor** `pow(in, this.exponentB)`


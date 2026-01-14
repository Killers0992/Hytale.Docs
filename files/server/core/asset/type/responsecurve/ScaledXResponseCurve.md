# server/core/asset/type/responsecurve/ScaledXResponseCurve.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/responsecurve/ScaledXResponseCurve.java`

## Types

### class `ScaledXResponseCurve`

```java
public class ScaledXResponseCurve extends ScaledResponseCurve /* */
```

#### Fields

- `BuilderCodec<ScaledXResponseCurve> CODEC`  
  _final_
- `ResponseCurve curve`
- `double[] DEFAULT_RANGE`  
  _final_
- `int index`
- `double maxX`
- `double minX`
- `double normalisedX`
- `String responseCurve`  
  _protected_
- `ResponseCurve.Reference responseCurveReference`  
  _protected_
- `double[] xRange`  
  _protected_

#### Methods / Constructors

- **ctor** `afterDecode(curve -> { if (curve.responseCurve != null)`
- **ctor** `build()`
- **ctor** `clamp(x, minX, maxX)`
- **method** `double computeNormalisedY(double x)`  
  _protected_
- **method** `double computeY(double x)`  
  _public_
- **ctor** `computeY(normalisedX)`
- **ctor** `get()`
- **ctor** `getIndex(curve.responseCurve)`
- **method** `String getResponseCurve()`  
  _public_
- **method** `double[] getXRange()`  
  _public_
- **method** `public ScaledXResponseCurve(String responseCurve, double[] xRange)`
- **method** `protected ScaledXResponseCurve()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`


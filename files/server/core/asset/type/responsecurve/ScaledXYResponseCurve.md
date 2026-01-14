# server/core/asset/type/responsecurve/ScaledXYResponseCurve.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/responsecurve/ScaledXYResponseCurve.java`

## Types

### class `ScaledXYResponseCurve`

```java
public class ScaledXYResponseCurve extends ScaledXResponseCurve /* */
```

#### Fields

- `BuilderCodec<ScaledXYResponseCurve> CODEC`  
  _final_
- `double maxY`
- `double minY`
- `double normalisedY`
- `double[] yRange`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `computeNormalisedY(x)`
- **method** `double computeY(double x)`  
  _public_
- **method** `double[] getYRange()`  
  _public_
- **method** `public ScaledXYResponseCurve(String responseCurve, double[] xRange, double[] yRange)`
- **method** `protected ScaledXYResponseCurve()`
- **ctor** `super(responseCurve, xRange)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`


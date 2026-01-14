# server/core/asset/type/responsecurve/config/SineWaveResponseCurve.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/responsecurve/config/SineWaveResponseCurve.java`

## Types

### class `SineWaveResponseCurve`

```java
public class SineWaveResponseCurve extends ResponseCurve /* */
```

#### Fields

- `double amplitude`  
  _protected_
- `BuilderCodec<SineWaveResponseCurve> CODEC`  
  _final_
- `double frequency`  
  _protected_
- `double horizontalShift`  
  _protected_
- `double verticalShift`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `double computeY(double x)`  
  _public_
- **method** `double getAmplitude()`  
  _public_
- **method** `double getFrequency()`  
  _public_
- **method** `double getHorizontalShift()`  
  _public_
- **method** `double getVerticalShift()`  
  _public_
- **method** `new IllegalArgumentException("X must be between 0.0 and 1.0")`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`


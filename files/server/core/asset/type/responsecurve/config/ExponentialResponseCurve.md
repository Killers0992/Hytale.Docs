# server/core/asset/type/responsecurve/config/ExponentialResponseCurve.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/responsecurve/config/ExponentialResponseCurve.java`

## Types

### class `ExponentialResponseCurve`

```java
public class ExponentialResponseCurve extends ResponseCurve /* */
```

#### Fields

- `BuilderCodec<ExponentialResponseCurve> CODEC`  
  _final_
- `double exponent`  
  _protected_
- `double horizontalShift`  
  _protected_
- `double slope`  
  _protected_
- `double verticalShift`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `double computeY(double x)`  
  _public_
- **method** `public ExponentialResponseCurve(double slope, double exponent, double horizontalShift, double verticalShift)`
- **method** `public ExponentialResponseCurve(String id)`
- **method** `protected ExponentialResponseCurve()`
- **method** `double getExponent()`  
  _public_
- **method** `double getHorizontalShift()`  
  _public_
- **method** `double getSlope()`  
  _public_
- **method** `double getVerticalShift()`  
  _public_
- **method** `new IllegalArgumentException("X must be between 0.0 and 1.0")`
- **ctor** `super(id)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`


# server/core/asset/type/responsecurve/config/LogisticResponseCurve.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/responsecurve/config/LogisticResponseCurve.java`

## Types

### class `LogisticResponseCurve`

```java
public class LogisticResponseCurve extends ResponseCurve /* */
```

#### Fields

- `double ceiling`  
  _protected_
- `BuilderCodec<LogisticResponseCurve> CODEC`  
  _final_
- `double horizontalShift`  
  _protected_
- `double rateOfChange`  
  _protected_
- `double verticalShift`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `double computeY(double x)`  
  _public_
- **method** `double getCeiling()`  
  _public_
- **method** `double getHorizontalShift()`  
  _public_
- **method** `double getRateOfChange()`  
  _public_
- **method** `double getVerticalShift()`  
  _public_
- **method** `new IllegalArgumentException("X must be between 0.0 and 1.0")`
- **method** `public LogisticResponseCurve(double rateOfChange, double ceiling, double horizontalShift, double verticalShift)`
- **method** `protected LogisticResponseCurve()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`


# procedurallib/property/CurveNoiseProperty$PowerCurve.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/property/CurveNoiseProperty$PowerCurve.java`

## Types

### class `PowerCurve`

```java
public class PowerCurve implements DoubleUnaryOperator /* */
```

#### Fields

- `double a`  
  _final_
- `double b`  
  _final_
- `double MAX`  
  _final_

#### Methods / Constructors

- **method** `double applyAsDouble(double operand)`  
  _public_
- **ctor** `clamp(a, 0.0D, 10.0D)`
- **ctor** `clamp(b, -this.a, 10.0D)`
- **ctor** `pow(operand, this.a + this.b * operand)`
- **method** `public PowerCurve(double a, double b)`
- **method** `String toString()`  
  _public_


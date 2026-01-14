# procedurallib/property/CurveNoiseProperty.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/property/CurveNoiseProperty.java`

## Types

### class `CurveNoiseProperty`

```java
public class CurveNoiseProperty implements NoiseProperty
```

#### Fields

- `double a`  
  _final_
- `double b`  
  _final_
- `DoubleUnaryOperator function`  
  _final_
- `double MAX`  
  _final_
- `NoiseProperty noise`  
  _final_
- `double value`
- `double value`

#### Methods / Constructors

- **ctor** `applyAsDouble(value)`
- **ctor** `applyAsDouble(value)`
- **method** `double applyAsDouble(double operand)`  
  _public_
- **ctor** `clamp(a, 0.0D, 10.0D)`
- **ctor** `clamp(b, -this.a, 10.0D)`
- **method** `public CurveNoiseProperty(NoiseProperty noise, DoubleUnaryOperator function)`
- **method** `double get(int seed, double x, double y)`  
  _public_
- **ctor** `get(seed, x, y)`
- **method** `double get(int seed, double x, double y, double z)`  
  _public_
- **ctor** `get(seed, x, y, z)`
- **ctor** `pow(operand, this.a + this.b * operand)`
- **method** `public PowerCurve(double a, double b)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `PowerCurve`

```java
static class PowerCurve implements DoubleUnaryOperator /* */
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


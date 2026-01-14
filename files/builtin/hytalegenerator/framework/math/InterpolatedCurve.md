# builtin/hytalegenerator/framework/math/InterpolatedCurve.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/framework/math/InterpolatedCurve.java`

## Types

### class `InterpolatedCurve`

```java
public class InterpolatedCurve implements Double2DoubleFunction /* */
```

#### Fields

- `double a`
- `double aRatio`
- `double bRatio`
- `double distance`  
  _final_
- `Double2DoubleFunction functionA`  
  _final_
- `Double2DoubleFunction functionB`  
  _final_
- `double positionA`  
  _final_
- `double positionB`  
  _final_
- `double smoothTransition`  
  _final_
- `double v`
- `return v`

#### Methods / Constructors

- **ctor** `cos(a)`
- **method** `double get(double x)`  
  _public_
- **ctor** `get(x)`
- **ctor** `get(x)`
- **ctor** `get(x)`
- **ctor** `if(smoothTransition < 0.0D || smoothTransition > 1.0D)`
- **method** `new IllegalArgumentException()`
- **method** `public InterpolatedCurve(double positionA, double positionB, double smoothTransition, @Nonnull Double2DoubleFunction functionA, @Nonnull Double2DoubleFunction functionB)`
- **ctor** `max(positionA, positionB)`
- **ctor** `min(positionA, positionB)`
- **method** `double transitionCurve(double ratio)`  
  _public_


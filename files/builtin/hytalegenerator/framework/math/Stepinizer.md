# builtin/hytalegenerator/framework/math/Stepinizer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/framework/math/Stepinizer.java`

## Types

### class `Stepinizer`

```java
public class Stepinizer implements Function<Double, Double>, Double2DoubleFunction
```

#### Fields

- `double bottomSmooth`  
  _private_
- `double bottomStep`
- `double midPoint`
- `double polarity`
- `double remainder`
- `double result`
- `return result`
- `double slope`  
  _private_
- `double steepness`
- `double stepSize`  
  _private_
- `double stepSizeHalf`  
  _private_
- `return this`
- `return this`
- `return this`
- `double topSmooth`  
  _private_
- `double topStep`

#### Methods / Constructors

- **method** `double apply(double x)`  
  _public_
- **ctor** `bottomStep(x)`
- **method** `double bottomStep(double x)`  
  _private_
- **method** `double closestStep(double x)`  
  _private_
- **method** `return get(x)`
- **method** `double get(double x)`  
  _public_
- **ctor** `if(polarity < 0.0D)`
- **method** `new IllegalArgumentException("invalid values provided")`
- **method** `new IllegalArgumentException("negative slope")`
- **method** `new IllegalArgumentException("negative size")`
- **ctor** `normalize(-1.0D, 1.0D, bottomStep, topStep, result)`
- **ctor** `polarity(x)`
- **method** `double polarity(double x)`  
  _private_
- **ctor** `setEdgeSlope(1.0D)`
- **method** `Stepinizer setEdgeSlope(double slope)`  
  _public_
- **ctor** `setSmooth(1.0D, 1.0D)`
- **method** `Stepinizer setSmooth(double top, double bottom)`  
  _public_
- **ctor** `setStep(1.0D)`
- **method** `Stepinizer setStep(double size)`  
  _public_
- **ctor** `smoothMax(this.bottomSmooth, steepness, -1.0D)`
- **ctor** `smoothMin(this.topSmooth, steepness, 1.0D)`
- **ctor** `steepness(polarity)`
- **method** `double steepness(double x)`  
  _private_
- **method** `public Stepinizer()`
- **ctor** `topStep(x)`
- **method** `double topStep(double x)`  
  _private_


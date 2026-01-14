# builtin/hytalegenerator/framework/math/MultipliedIteration.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/framework/math/MultipliedIteration.java`

## Types

### class `MultipliedIteration`

```java
public class MultipliedIteration
```

#### Fields

- `double candidate`
- `double currentSize`
- `int iterations`
- `return iterations`
- `int result`

#### Methods / Constructors

- **ctor** `calculateIterations(candidate, startValue, endValue)`
- **method** `int calculateIterations(double multiplier, double startValue, double endValue)`  
  _static_
- **method** `double calculateMultiplier(double startValue, double endValue, int numberOfIterations, double precision)`  
  _static_
- **ctor** `if(numberOfIterations <= 0)`
- **ctor** `if(precision <= 0.0D)`
- **method** `new IllegalArgumentException("start smaller than end")`
- **method** `new IllegalArgumentException("number of iterations must be greater than 0")`
- **method** `new IllegalArgumentException("precision must be greater than 0")`
- **ctor** `min(candidate, 0.99999D)`
- **ctor** `while(candidate < 1.0D)`
- **ctor** `while(currentSize > endValue)`


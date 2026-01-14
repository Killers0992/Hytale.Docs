# builtin/hytalegenerator/rangemaps/DoubleRange.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/rangemaps/DoubleRange.java`

## Types

### class `DoubleRange`

```java
public class DoubleRange
```

#### Fields

- `boolean inclusiveMax`  
  _private_
- `boolean inclusiveMin`  
  _private_
- `double max`  
  _private_
- `double min`  
  _private_

#### Methods / Constructors

- **method** `public DoubleRange(double min, boolean inclusiveMin, double max, boolean inclusiveMax)`
- **method** `new DoubleRange(min, true, max, true)`
- **method** `new DoubleRange(min, false, max, false)`
- **method** `DoubleRange exclusive(double min, double max)`  
  _static_
- **method** `double getMax()`  
  _public_
- **method** `double getMin()`  
  _public_
- **method** `new IllegalArgumentException("min greater than max")`
- **method** `boolean includes(double v)`  
  _public_
- **method** `DoubleRange inclusive(double min, double max)`  
  _static_
- **method** `boolean isInclusiveMax()`  
  _public_
- **method** `boolean isInclusiveMin()`  
  _public_


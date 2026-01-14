# server/npc/decisionmaker/core/EvaluationContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/EvaluationContext.java`

## Types

### class `EvaluationContext`

```java
public class EvaluationContext
```

#### Fields

- `long lastUsedNanos`  
  _private_
- `double minimumUtility`  
  _private_
- `double minimumWeightCoefficient`  
  _private_
- `float predictability`  
  _private_

#### Methods / Constructors

- **method** `long getLastUsedNanos()`  
  _public_
- **method** `double getMinimumUtility()`  
  _public_
- **method** `double getMinimumWeightCoefficient()`  
  _public_
- **method** `float getPredictability()`  
  _public_
- **method** `new IllegalArgumentException("Minimum utility must be greater than or equal to 0 and less than 1!")`
- **method** `new IllegalArgumentException("Minimum weight coefficient must be greater than or equal to 0!")`
- **method** `new IllegalArgumentException("Predictability must be a value between 0 and 1!")`
- **method** `void reset()`  
  _public_
- **method** `void setLastUsedNanos(long lastUsedNanos)`  
  _public_
- **method** `void setMinimumUtility(double minimumUtility)`  
  _public_
- **method** `void setMinimumWeightCoefficient(double minimumWeightCoefficient)`  
  _public_
- **method** `void setPredictability(float predictability)`  
  _public_


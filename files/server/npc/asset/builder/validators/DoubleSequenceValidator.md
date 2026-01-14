# server/npc/asset/builder/validators/DoubleSequenceValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/DoubleSequenceValidator.java`

## Types

### class `DoubleSequenceValidator`

```java
public class DoubleSequenceValidator extends DoubleArrayValidator /* */
```

#### Fields

- `return false`
- `return false`
- `int i`
- `double lower`  
  _final_
- `RelationalOperator relationLower`  
  _final_
- `RelationalOperator relationSequence`  
  _final_
- `RelationalOperator relationUpper`  
  _final_
- `return true`
- `double upper`  
  _final_
- `DoubleSequenceValidator VALIDATOR_BETWEEN_01`  
  _final_
- `return VALIDATOR_BETWEEN_01`
- `DoubleSequenceValidator VALIDATOR_BETWEEN_01_MONOTONIC`  
  _final_
- `return VALIDATOR_BETWEEN_01_MONOTONIC`
- `DoubleSequenceValidator VALIDATOR_BETWEEN_01_WEAKLY_MONOTONIC`  
  _final_
- `return VALIDATOR_BETWEEN_01_WEAKLY_MONOTONIC`
- `DoubleSequenceValidator VALIDATOR_MONOTONIC`  
  _final_
- `return VALIDATOR_MONOTONIC`
- `DoubleSequenceValidator VALIDATOR_WEAKLY_MONOTONIC`  
  _final_
- `return VALIDATOR_WEAKLY_MONOTONIC`
- `double value`

#### Methods / Constructors

- **method** `DoubleSequenceValidator between(double lower, double upper)`  
  _static_
- **method** `DoubleSequenceValidator between01()`  
  _static_
- **method** `DoubleSequenceValidator between01Monotonic()`  
  _static_
- **method** `DoubleSequenceValidator between01WeaklyMonotonic()`  
  _static_
- **method** `DoubleSequenceValidator betweenMonotonic(double lower, double upper)`  
  _static_
- **method** `DoubleSequenceValidator betweenWeaklyMonotonic(double lower, double upper)`  
  _static_
- **method** `new DoubleSequenceValidator(RelationalOperator.GreaterEqual, 0.0D, RelationalOperator.LessEqual, 1.0D, null)`
- **method** `new DoubleSequenceValidator(RelationalOperator.GreaterEqual, 0.0D, RelationalOperator.LessEqual, 1.0D, RelationalOperator.LessEqual)`
- **method** `new DoubleSequenceValidator(RelationalOperator.GreaterEqual, 0.0D, RelationalOperator.LessEqual, 1.0D, RelationalOperator.Less)`
- **method** `new DoubleSequenceValidator(RelationalOperator.GreaterEqual, -1.7976931348623157E308D, RelationalOperator.LessEqual, Double.MAX_VALUE, RelationalOperator.LessEqual)`
- **method** `new DoubleSequenceValidator(RelationalOperator.GreaterEqual, -1.7976931348623157E308D, RelationalOperator.LessEqual, Double.MAX_VALUE, RelationalOperator.Less)`
- **method** `private DoubleSequenceValidator(RelationalOperator relationLower, double lower, RelationalOperator relationUpper, double upper, RelationalOperator relationSequence)`
- **method** `new DoubleSequenceValidator(RelationalOperator.GreaterEqual, lower, RelationalOperator.LessEqual, upper, null)`
- **method** `new DoubleSequenceValidator(RelationalOperator.GreaterEqual, lower, RelationalOperator.LessEqual, upper, RelationalOperator.LessEqual)`
- **method** `new DoubleSequenceValidator(RelationalOperator.GreaterEqual, lower, RelationalOperator.LessEqual, upper, RelationalOperator.Less)`
- **method** `new DoubleSequenceValidator(RelationalOperator.Greater, lower, RelationalOperator.LessEqual, upper, null)`
- **method** `new DoubleSequenceValidator(RelationalOperator.Greater, lower, RelationalOperator.LessEqual, upper, RelationalOperator.LessEqual)`
- **method** `new DoubleSequenceValidator(RelationalOperator.Greater, lower, RelationalOperator.LessEqual, upper, RelationalOperator.Less)`
- **method** `String errorMessage(double[] value)`  
  _public_
- **method** `String errorMessage(double[] value, String name)`  
  _public_
- **method** `return errorMessage0(value, "Array")`
- **method** `return errorMessage0(value, "\"" + name + "\"")`
- **method** `String errorMessage0(double[] value, String name)`  
  _private_
- **ctor** `for(int i = 0; i < values.length; i++)`
- **method** `DoubleSequenceValidator fromExclToIncl(double lower, double upper)`  
  _static_
- **method** `DoubleSequenceValidator fromExclToInclMonotonic(double lower, double upper)`  
  _static_
- **method** `DoubleSequenceValidator fromExclToInclWeaklyMonotonic(double lower, double upper)`  
  _static_
- **method** `DoubleSequenceValidator monotonic()`  
  _static_
- **method** `boolean test(@Nonnull double[] values)`  
  _public_
- **method** `DoubleSequenceValidator weaklyMonotonic()`  
  _static_


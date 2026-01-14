# server/npc/asset/builder/validators/IntSequenceValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/IntSequenceValidator.java`

## Types

### class `IntSequenceValidator`

```java
public class IntSequenceValidator extends IntArrayValidator /* */
```

#### Fields

- `return false`
- `return false`
- `int i`
- `int lower`  
  _final_
- `RelationalOperator relationLower`  
  _final_
- `RelationalOperator relationSequence`  
  _final_
- `RelationalOperator relationUpper`  
  _final_
- `return true`
- `int upper`  
  _final_
- `IntSequenceValidator VALIDATOR_BETWEEN_01`  
  _final_
- `return VALIDATOR_BETWEEN_01`
- `IntSequenceValidator VALIDATOR_BETWEEN_01_MONOTONIC`  
  _final_
- `return VALIDATOR_BETWEEN_01_MONOTONIC`
- `IntSequenceValidator VALIDATOR_BETWEEN_01_WEAKLY_MONOTONIC`  
  _final_
- `return VALIDATOR_BETWEEN_01_WEAKLY_MONOTONIC`
- `int value`

#### Methods / Constructors

- **method** `IntSequenceValidator between(int lower, int upper)`  
  _static_
- **method** `IntSequenceValidator between01()`  
  _static_
- **method** `IntSequenceValidator between01Monotonic()`  
  _static_
- **method** `IntSequenceValidator between01WeaklyMonotonic()`  
  _static_
- **method** `IntSequenceValidator betweenMonotonic(int lower, int upper)`  
  _static_
- **method** `IntSequenceValidator betweenWeaklyMonotonic(int lower, int upper)`  
  _static_
- **method** `String errorMessage(int[] value)`  
  _public_
- **method** `String errorMessage(int[] value, String name)`  
  _public_
- **method** `return errorMessage0(value, "Array")`
- **method** `return errorMessage0(value, "\"" + name + "\"")`
- **method** `String errorMessage0(int[] value, String name)`  
  _private_
- **ctor** `for(int i = 0; i < values.length; i++)`
- **method** `IntSequenceValidator fromExclToIncl(int lower, int upper)`  
  _static_
- **method** `IntSequenceValidator fromExclToInclMonotonic(int lower, int upper)`  
  _static_
- **method** `IntSequenceValidator fromExclToInclWeaklyMonotonic(int lower, int upper)`  
  _static_
- **method** `new IntSequenceValidator(RelationalOperator.GreaterEqual, 0, RelationalOperator.LessEqual, 1, null)`
- **method** `new IntSequenceValidator(RelationalOperator.GreaterEqual, 0, RelationalOperator.LessEqual, 1, RelationalOperator.LessEqual)`
- **method** `new IntSequenceValidator(RelationalOperator.GreaterEqual, 0, RelationalOperator.LessEqual, 1, RelationalOperator.Less)`
- **method** `private IntSequenceValidator(RelationalOperator relationLower, int lower, RelationalOperator relationUpper, int upper, RelationalOperator relationSequence)`
- **method** `new IntSequenceValidator(RelationalOperator.GreaterEqual, lower, RelationalOperator.LessEqual, upper, null)`
- **method** `new IntSequenceValidator(RelationalOperator.GreaterEqual, lower, RelationalOperator.LessEqual, upper, RelationalOperator.LessEqual)`
- **method** `new IntSequenceValidator(RelationalOperator.GreaterEqual, lower, RelationalOperator.LessEqual, upper, RelationalOperator.Less)`
- **method** `new IntSequenceValidator(RelationalOperator.Greater, lower, RelationalOperator.LessEqual, upper, null)`
- **method** `new IntSequenceValidator(RelationalOperator.Greater, lower, RelationalOperator.LessEqual, upper, RelationalOperator.LessEqual)`
- **method** `new IntSequenceValidator(RelationalOperator.Greater, lower, RelationalOperator.LessEqual, upper, RelationalOperator.Less)`
- **method** `boolean test(@Nonnull int[] values)`  
  _public_


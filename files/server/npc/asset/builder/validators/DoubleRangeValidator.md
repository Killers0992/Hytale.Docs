# server/npc/asset/builder/validators/DoubleRangeValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/DoubleRangeValidator.java`

## Types

### class `DoubleRangeValidator`

```java
public class DoubleRangeValidator extends DoubleValidator /* */
```

#### Fields

- `double lower`  
  _final_
- `RelationalOperator relationLower`  
  _final_
- `RelationalOperator relationUpper`  
  _final_
- `double upper`  
  _final_
- `DoubleRangeValidator VALIDATOR_BETWEEN_01`  
  _final_
- `return VALIDATOR_BETWEEN_01`

#### Methods / Constructors

- **method** `DoubleRangeValidator between(double lower, double upper)`  
  _static_
- **method** `DoubleRangeValidator between01()`  
  _static_
- **method** `new DoubleRangeValidator(RelationalOperator.GreaterEqual, 0.0D, RelationalOperator.LessEqual, 1.0D)`
- **method** `private DoubleRangeValidator(RelationalOperator relationLower, double lower, RelationalOperator relationUpper, double upper)`
- **method** `new DoubleRangeValidator(RelationalOperator.GreaterEqual, lower, RelationalOperator.LessEqual, upper)`
- **method** `new DoubleRangeValidator(RelationalOperator.Greater, lower, RelationalOperator.LessEqual, upper)`
- **method** `new DoubleRangeValidator(RelationalOperator.Greater, lower, RelationalOperator.Less, upper)`
- **method** `String errorMessage(double value)`  
  _public_
- **method** `String errorMessage(double value, String name)`  
  _public_
- **method** `return errorMessage0(value, "Value")`
- **method** `return errorMessage0(value, "\"" + name + "\"")`
- **method** `String errorMessage0(double value, String name)`  
  _private_
- **method** `DoubleRangeValidator fromExclToExcl(double lower, double upper)`  
  _static_
- **method** `DoubleRangeValidator fromExclToIncl(double lower, double upper)`  
  _static_
- **method** `boolean test(double value)`  
  _public_


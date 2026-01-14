# server/npc/asset/builder/validators/IntRangeValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/IntRangeValidator.java`

## Types

### class `IntRangeValidator`

```java
public class IntRangeValidator extends IntValidator /* */
```

#### Fields

- `int lower`  
  _final_
- `RelationalOperator relationLower`  
  _final_
- `RelationalOperator relationUpper`  
  _final_
- `int upper`  
  _final_

#### Methods / Constructors

- **method** `IntRangeValidator between(int lower, int upper)`  
  _static_
- **method** `String errorMessage(int value)`  
  _public_
- **method** `String errorMessage(int value, String name)`  
  _public_
- **method** `return errorMessage0(value, "Value")`
- **method** `return errorMessage0(value, "\"" + name + "\"")`
- **method** `String errorMessage0(int value, String name)`  
  _private_
- **method** `IntRangeValidator fromExclToIncl(int lower, int upper)`  
  _static_
- **method** `IntRangeValidator fromInclToExcl(int lower, int upper)`  
  _static_
- **method** `public IntRangeValidator(RelationalOperator relationLower, int lower, RelationalOperator relationUpper, int upper)`
- **method** `new IntRangeValidator(RelationalOperator.GreaterEqual, lower, RelationalOperator.Less, upper)`
- **method** `new IntRangeValidator(RelationalOperator.Greater, lower, RelationalOperator.LessEqual, upper)`
- **method** `new IntRangeValidator(RelationalOperator.GreaterEqual, lower, RelationalOperator.LessEqual, upper)`
- **method** `boolean test(int value)`  
  _public_


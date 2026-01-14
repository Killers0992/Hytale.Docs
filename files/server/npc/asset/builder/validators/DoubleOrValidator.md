# server/npc/asset/builder/validators/DoubleOrValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/DoubleOrValidator.java`

## Types

### class `DoubleOrValidator`

```java
public class DoubleOrValidator extends DoubleValidator /* */
```

#### Fields

- `DoubleOrValidator GREATER_EQUAL_0_OR_MINUS_1`  
  _final_
- `return GREATER_EQUAL_0_OR_MINUS_1`
- `RelationalOperator relationOne`  
  _final_
- `RelationalOperator relationTwo`  
  _final_
- `double valueOne`  
  _final_
- `double valueTwo`  
  _final_

#### Methods / Constructors

- **method** `new DoubleOrValidator(RelationalOperator.GreaterEqual, 0.0D, RelationalOperator.Equal, -1.0D)`
- **method** `private DoubleOrValidator(RelationalOperator relationOne, double valueOne, RelationalOperator relationTwo, double valueTwo)`
- **method** `String errorMessage(double value)`  
  _public_
- **method** `String errorMessage(double value, String name)`  
  _public_
- **method** `return errorMessage0(value, "Value")`
- **method** `return errorMessage0(value, "\"" + name + "\"")`
- **method** `String errorMessage0(double value, String name)`  
  _private_
- **method** `DoubleOrValidator greaterEqual0OrMinus1()`  
  _static_
- **method** `boolean test(double value)`  
  _public_


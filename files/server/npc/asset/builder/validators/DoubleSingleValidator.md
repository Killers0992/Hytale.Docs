# server/npc/asset/builder/validators/DoubleSingleValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/DoubleSingleValidator.java`

## Types

### class `DoubleSingleValidator`

```java
public class DoubleSingleValidator extends DoubleValidator /* */
```

#### Fields

- `RelationalOperator relation`  
  _final_
- `DoubleSingleValidator VALIDATOR_GREATER_0`  
  _final_
- `return VALIDATOR_GREATER_0`
- `DoubleSingleValidator VALIDATOR_GREATER_EQUAL_0`  
  _final_
- `return VALIDATOR_GREATER_EQUAL_0`
- `double value`  
  _final_

#### Methods / Constructors

- **method** `return compare(value, this.relation, this.value)`
- **method** `new DoubleSingleValidator(RelationalOperator.Greater, 0.0D)`
- **method** `new DoubleSingleValidator(RelationalOperator.GreaterEqual, 0.0D)`
- **method** `private DoubleSingleValidator(RelationalOperator relation, double value)`
- **method** `new DoubleSingleValidator(RelationalOperator.Greater, threshold)`
- **method** `String errorMessage(double value)`  
  _public_
- **method** `String errorMessage(double value, String name)`  
  _public_
- **method** `return errorMessage0(value, "Value")`
- **method** `return errorMessage0(value, "\"" + name + "\"")`
- **method** `String errorMessage0(double value, String name)`  
  _private_
- **method** `DoubleSingleValidator greater(double threshold)`  
  _static_
- **method** `DoubleSingleValidator greater0()`  
  _static_
- **method** `DoubleSingleValidator greaterEqual0()`  
  _static_
- **method** `boolean test(double value)`  
  _public_


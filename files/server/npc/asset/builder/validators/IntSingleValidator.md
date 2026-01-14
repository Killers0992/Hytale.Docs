# server/npc/asset/builder/validators/IntSingleValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/IntSingleValidator.java`

## Types

### class `IntSingleValidator`

```java
public class IntSingleValidator extends IntValidator /* */
```

#### Fields

- `RelationalOperator relation`  
  _final_
- `IntSingleValidator VALIDATOR_GREATER_0`  
  _final_
- `return VALIDATOR_GREATER_0`
- `IntSingleValidator VALIDATOR_GREATER_EQUAL_0`  
  _final_
- `return VALIDATOR_GREATER_EQUAL_0`
- `int value`  
  _final_

#### Methods / Constructors

- **method** `return compare(value, this.relation, this.value)`
- **method** `String errorMessage(int value)`  
  _public_
- **method** `String errorMessage(int value, String name)`  
  _public_
- **method** `return errorMessage0(value, "Value")`
- **method** `return errorMessage0(value, "\"" + name + "\"")`
- **method** `String errorMessage0(int value, String name)`  
  _private_
- **method** `IntValidator greater0()`  
  _static_
- **method** `IntValidator greaterEqual0()`  
  _static_
- **method** `new IntSingleValidator(RelationalOperator.GreaterEqual, 0)`
- **method** `new IntSingleValidator(RelationalOperator.Greater, 0)`
- **method** `private IntSingleValidator(RelationalOperator relation, int value)`
- **method** `boolean test(int value)`  
  _public_


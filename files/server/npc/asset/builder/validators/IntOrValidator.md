# server/npc/asset/builder/validators/IntOrValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/IntOrValidator.java`

## Types

### class `IntOrValidator`

```java
public class IntOrValidator extends IntValidator /* */
```

#### Fields

- `RelationalOperator relationOne`  
  _final_
- `RelationalOperator relationTwo`  
  _final_
- `int valueOne`  
  _final_
- `int valueTwo`  
  _final_

#### Methods / Constructors

- **method** `String errorMessage(int value)`  
  _public_
- **method** `String errorMessage(int value, String name)`  
  _public_
- **method** `return errorMessage0(value, "Value")`
- **method** `return errorMessage0(value, "\"" + name + "\"")`
- **method** `String errorMessage0(int value, String name)`  
  _private_
- **method** `IntOrValidator greater0OrMinus1()`  
  _static_
- **method** `private IntOrValidator(RelationalOperator relationOne, int valueOne, RelationalOperator relationTwo, int valueTwo)`
- **method** `new IntOrValidator(RelationalOperator.Greater, 0, RelationalOperator.Equal, -1)`
- **method** `boolean test(int value)`  
  _public_


# server/npc/asset/builder/validators/StateStringValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/StateStringValidator.java`

## Types

### class `StateStringValidator`

```java
public class StateStringValidator extends StringValidator
```

#### Fields

- `boolean allowEmptyMain`  
  _final_
- `boolean allowNull`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `boolean mainStateOnly`  
  _final_
- `String statePart`
- `String statePart`
- `String[] stateParts`  
  _private_

#### Methods / Constructors

- **method** `String errorMessage(String value)`  
  _public_
- **method** `String errorMessage(String value, String name)`  
  _public_
- **ctor** `format("%s is not a valid format for a state string. May only contain one . separator and must not be empty.%s%s", new Object[] { value, /* 43 */ this.allowEmptyMain ? "" : " Main state must not be empty.", this.mainStateOnly ? " Sub state must not be set." : "" })`
- **ctor** `format("Parameter %s, %s is not a valid format for a state string. May only contain one . separator and must not be empty.%s%s", new Object[] { name, value, /* 50 */ this.allowEmptyMain ? "" : " Main state must not be empty.", this.mainStateOnly ? " Sub state must not be set." : "" })`
- **method** `StateStringValidator get()`  
  _static_
- **method** `String getMainState()`  
  _public_
- **method** `String getSubState()`  
  _public_
- **method** `boolean hasMainState()`  
  _public_
- **method** `boolean hasSubState()`  
  _public_
- **ctor** `if(this.stateParts.length > 1 && this.allowEmptyMain)`
- **method** `StateStringValidator mainStateOnly()`  
  _static_
- **method** `StateStringValidator requireMainState()`  
  _static_
- **method** `StateStringValidator requireMainStateOrNull()`  
  _static_
- **ctor** `split("\\.")`
- **method** `private StateStringValidator(boolean allowEmptyMain, boolean mainStateOnly, boolean allowNull)`
- **method** `new StateStringValidator(true, false, false)`
- **method** `new StateStringValidator(false, true, false)`
- **method** `new StateStringValidator(false, false, false)`
- **method** `new StateStringValidator(false, false, true)`
- **method** `boolean test(@Nullable String value)`  
  _public_


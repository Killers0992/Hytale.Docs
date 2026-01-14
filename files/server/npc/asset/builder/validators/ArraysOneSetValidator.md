# server/npc/asset/builder/validators/ArraysOneSetValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/ArraysOneSetValidator.java`

## Types

### class `ArraysOneSetValidator`

```java
public class ArraysOneSetValidator extends Validator /* */
```

#### Fields

- `String[] attributes`  
  _final_
- `return false`
- `return true`

#### Methods / Constructors

- **method** `boolean arrayContainsNonEmptyString(@Nullable String[] array)`  
  _static_
- **method** `private ArraysOneSetValidator(String[] attributes)`
- **method** `new ArraysOneSetValidator(new String[] { attribute1, attribute2 })`
- **method** `new ArraysOneSetValidator(attributes)`
- **ctor** `for(String value : array)`
- **ctor** `format("%s or %s must be provided in %s!", new Object[] { attr1, attr2, context })`
- **method** `String formatErrorMessage(String attr1, String attr2, String context)`  
  _static_
- **ctor** `if(array != null)`
- **method** `boolean validate(String[] value1, String[] value2)`  
  _static_
- **method** `ArraysOneSetValidator withAttributes(String attribute1, String attribute2)`  
  _static_
- **method** `ArraysOneSetValidator withAttributes(String[] attributes)`  
  _static_


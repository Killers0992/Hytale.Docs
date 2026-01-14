# server/npc/asset/builder/validators/StringsAtMostOneValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/StringsAtMostOneValidator.java`

## Types

### class `StringsAtMostOneValidator`

```java
public class StringsAtMostOneValidator extends Validator
```

#### Fields

- `String[] attributes`  
  _final_

#### Methods / Constructors

- **method** `String errorMessage(String string1, String string2, String context)`  
  _static_
- **method** `return errorMessage(string1, "Value1", string2, "Value2", context)`
- **method** `String errorMessage(String string1, String attribute1, String string2, String attribute2, String context)`  
  _static_
- **ctor** `format("Both %s and %s are set to values. At most only 1 of the variables should be set in %s.", new Object[] { attribute1, attribute2, context })`
- **method** `private StringsAtMostOneValidator(String[] attributes)`
- **method** `new StringsAtMostOneValidator(new String[] { attribute1, attribute2 })`
- **method** `new StringsAtMostOneValidator(attributes)`
- **method** `boolean test(@Nullable String string1, @Nullable String string2)`  
  _static_
- **method** `StringsAtMostOneValidator withAttributes(String attribute1, String attribute2)`  
  _static_
- **method** `StringsAtMostOneValidator withAttributes(String[] attributes)`  
  _static_


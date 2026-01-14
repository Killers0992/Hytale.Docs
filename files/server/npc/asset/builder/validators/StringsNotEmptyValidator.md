# server/npc/asset/builder/validators/StringsNotEmptyValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/StringsNotEmptyValidator.java`

## Types

### class `StringsNotEmptyValidator`

```java
public class StringsNotEmptyValidator extends Validator /* */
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
- **ctor** `format("Either '%s' or '%s' must be non empty in %s", new Object[] { attribute1, attribute2, context })`
- **method** `private StringsNotEmptyValidator(String[] attributes)`
- **method** `new StringsNotEmptyValidator(new String[] { attribute1, attribute2 })`
- **method** `new StringsNotEmptyValidator(attributes)`
- **method** `boolean test(@Nullable String string1, @Nullable String string2)`  
  _static_
- **method** `StringsNotEmptyValidator withAttributes(String attribute1, String attribute2)`  
  _static_
- **method** `StringsNotEmptyValidator withAttributes(String[] attributes)`  
  _static_


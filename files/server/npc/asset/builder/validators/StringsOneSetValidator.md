# server/npc/asset/builder/validators/StringsOneSetValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/StringsOneSetValidator.java`

## Types

### class `StringsOneSetValidator`

```java
public class StringsOneSetValidator extends Validator
```

#### Fields

- `String[] attributes`  
  _final_
- `boolean str1IsEmpty`
- `boolean str2IsEmpty`

#### Methods / Constructors

- **method** `String errorMessage(String string1, String string2, String context)`  
  _static_
- **method** `return errorMessage(string1, "Value1", string2, "Value2", context)`
- **method** `String errorMessage(String string1, String attribute1, String string2, String attribute2, String context)`  
  _static_
- **ctor** `format("Only %s or %s must be set to some value in %s.", new Object[] { attribute1, attribute2, context })`
- **method** `return formatErrorMessage(string1, attribute1, string2, attribute2, context)`
- **method** `String formatErrorMessage(String string1, String attribute1, String string2, String attribute2, String context)`  
  _static_
- **ctor** `return(str1IsEmpty != str2IsEmpty)`
- **method** `private StringsOneSetValidator(String[] attributes)`
- **method** `new StringsOneSetValidator(new String[] { attribute1, attribute2 })`
- **method** `new StringsOneSetValidator(attributes)`
- **method** `boolean test(@Nullable String string1, @Nullable String string2)`  
  _static_
- **method** `StringsOneSetValidator withAttributes(String attribute1, String attribute2)`  
  _static_
- **method** `StringsOneSetValidator withAttributes(String[] attributes)`  
  _static_


# server/npc/asset/builder/validators/StringNullOrNotEmptyValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/StringNullOrNotEmptyValidator.java`

## Types

### class `StringNullOrNotEmptyValidator`

```java
public class StringNullOrNotEmptyValidator extends StringValidator /* */
```

#### Fields

- `StringNullOrNotEmptyValidator INSTANCE`  
  _final_
- `return INSTANCE`

#### Methods / Constructors

- **method** `String errorMessage(String value)`  
  _public_
- **method** `String errorMessage(String value, String name)`  
  _public_
- **method** `return errorMessage0(value, "Value")`
- **method** `return errorMessage0(value, "\"" + name + "\"")`
- **method** `String errorMessage0(String value, String name)`  
  _private_
- **method** `StringNullOrNotEmptyValidator get()`  
  _static_
- **method** `new StringNullOrNotEmptyValidator()`
- **method** `boolean test(@Nullable String value)`  
  _public_


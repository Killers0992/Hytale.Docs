# server/npc/asset/builder/validators/AnyBooleanValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/AnyBooleanValidator.java`

## Types

### class `AnyBooleanValidator`

```java
public class AnyBooleanValidator extends Validator /* */
```

#### Fields

- `String[] attributes`  
  _final_
- `return false`
- `return true`

#### Methods / Constructors

- **method** `private AnyBooleanValidator(@Nonnull String[] attributes)`
- **method** `new AnyBooleanValidator(new String[] { attribute1, attribute2 })`
- **method** `new AnyBooleanValidator(attributes)`
- **method** `String errorMessage(String[] attributes)`  
  _static_
- **method** `String errorMessage()`  
  _public_
- **method** `return errorMessage(this.attributes)`
- **ctor** `for(boolean value : values)`
- **ctor** `requireNonNull(attributes)`
- **method** `boolean test(@Nonnull boolean[] values)`  
  _static_
- **method** `AnyBooleanValidator withAttributes(String attribute1, String attribute2)`  
  _static_
- **method** `AnyBooleanValidator withAttributes(@Nonnull String[] attributes)`  
  _static_


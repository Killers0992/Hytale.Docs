# server/npc/asset/builder/validators/AtMostOneBooleanValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/AtMostOneBooleanValidator.java`

## Types

### class `AtMostOneBooleanValidator`

```java
public class AtMostOneBooleanValidator extends Validator /* */
```

#### Fields

- `String[] attributes`  
  _final_
- `int count`

#### Methods / Constructors

- **method** `private AtMostOneBooleanValidator(@Nonnull String[] attributes)`
- **method** `new AtMostOneBooleanValidator(new String[] { attribute1, attribute2 })`
- **method** `new AtMostOneBooleanValidator(attributes)`
- **method** `String errorMessage(String[] attributes)`  
  _static_
- **method** `String errorMessage()`  
  _public_
- **method** `return errorMessage(this.attributes)`
- **ctor** `for(boolean value : values)`
- **ctor** `requireNonNull(attributes)`
- **ctor** `return(count <= 1)`
- **method** `boolean test(@Nonnull boolean[] values)`  
  _static_
- **method** `AtMostOneBooleanValidator withAttributes(String attribute1, String attribute2)`  
  _static_
- **method** `AtMostOneBooleanValidator withAttributes(@Nonnull String[] attributes)`  
  _static_


# server/npc/asset/builder/validators/AnyPresentValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/AnyPresentValidator.java`

## Types

### class `AnyPresentValidator`

```java
public class AnyPresentValidator extends Validator /* */
```

#### Fields

- `String[] attributes`  
  _final_
- `return false`
- `return true`

#### Methods / Constructors

- **method** `private AnyPresentValidator(@Nonnull String[] attributes)`
- **method** `new AnyPresentValidator(new String[] { attribute1, attribute2 })`
- **method** `new AnyPresentValidator(attributes)`
- **method** `String errorMessage(String[] attributes)`  
  _static_
- **method** `String errorMessage()`  
  _public_
- **method** `return errorMessage(this.attributes)`
- **ctor** `for(BuilderObjectHelper<?> object : objects)`
- **ctor** `requireNonNull(attributes)`
- **method** `boolean test(@Nonnull BuilderObjectHelper<?>[] objects)`  
  _static_
- **method** `AnyPresentValidator withAttributes(String attribute1, String attribute2)`  
  _static_
- **method** `AnyPresentValidator withAttributes(@Nonnull String[] attributes)`  
  _static_


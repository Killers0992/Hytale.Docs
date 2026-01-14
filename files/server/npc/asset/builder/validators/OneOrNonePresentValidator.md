# server/npc/asset/builder/validators/OneOrNonePresentValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/OneOrNonePresentValidator.java`

## Types

### class `OneOrNonePresentValidator`

```java
public class OneOrNonePresentValidator extends Validator /* */
```

#### Fields

- `String[] attributes`  
  _final_
- `int i`
- `StringBuilder result`
- `String sep`

#### Methods / Constructors

- **method** `String errorMessage(@Nonnull String[] attributes, BuilderObjectHelper<?>[] objectHelpers)`  
  _static_
- **method** `String errorMessage(@Nonnull String[] attributes, boolean[] readStatus)`  
  _static_
- **method** `return errorMessage(attributes, i -> readStatus[i])`
- **method** `String errorMessage(@Nonnull String[] attributes, @Nonnull IntPredicate presentPredicate)`  
  _static_
- **ctor** `for(int i = 0; i < attributes.length; i++)`
- **ctor** `if(i == attributes.length - 1)`
- **method** `private OneOrNonePresentValidator(String... attributes)`
- **method** `new OneOrNonePresentValidator(attributes)`
- **ctor** `requireNonNull(attributes, "Attributes in OneOrNonePresentValidator must not be null")`
- **method** `new StringBuilder("Exactly one or none of ")`
- **method** `boolean test(@Nonnull BuilderObjectHelper<?>[] objects)`  
  _static_
- **method** `boolean test(@Nonnull boolean[] readStatus)`  
  _static_
- **method** `boolean test(@Nonnull BuilderObjectHelper<?> objectHelper1, @Nonnull BuilderObjectHelper<?> objectHelper2)`  
  _static_
- **method** `boolean test(@Nonnull BuilderObjectHelper<?> objectHelper1, @Nonnull BuilderObjectHelper<?> objectHelper2, @Nonnull BuilderObjectHelper<?> objectHelper3)`  
  _static_
- **method** `OneOrNonePresentValidator withAttributes(String... attributes)`  
  _static_


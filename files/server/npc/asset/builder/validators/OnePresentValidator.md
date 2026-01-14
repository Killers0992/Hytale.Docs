# server/npc/asset/builder/validators/OnePresentValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/OnePresentValidator.java`

## Types

### class `OnePresentValidator`

```java
public class OnePresentValidator extends Validator /* */
```

#### Fields

- `String[] attributes`  
  _final_
- `int count`
- `return count`
- `int i`
- `int i`
- `StringBuilder result`
- `String sep`
- `< size`

#### Methods / Constructors

- **method** `int countPresent(int size, @Nonnull IntPredicate presentPredicate)`  
  _static_
- **method** `int countPresent(@Nonnull BuilderObjectHelper<?> objectHelper)`  
  _static_
- **method** `int countPresent(@Nonnull BuilderObjectHelper<?> objectHelper1, @Nonnull BuilderObjectHelper<?> objectHelper2)`  
  _static_
- **ctor** `countPresent(objectHelper2)`
- **method** `int countPresent(@Nonnull BuilderObjectHelper<?> objectHelper1, @Nonnull BuilderObjectHelper<?> objectHelper2, @Nonnull BuilderObjectHelper<?> objectHelper3)`  
  _static_
- **ctor** `countPresent(objectHelper2, objectHelper3)`
- **method** `String errorMessage(@Nonnull String[] attributes, BuilderObjectHelper<?>[] objects)`  
  _static_
- **method** `String errorMessage(@Nonnull String[] attributes, boolean[] readStatus)`  
  _static_
- **method** `return errorMessage(attributes, i -> readStatus[i])`
- **method** `String errorMessage(@Nonnull String[] attributes, @Nonnull IntPredicate presentPredicate)`  
  _static_
- **ctor** `for(int i = 0; i < size; i++)`
- **ctor** `for(int i = 0; i < attributes.length; i++)`
- **ctor** `if(i == attributes.length - 1)`
- **method** `private OnePresentValidator(String... attributes)`
- **method** `new OnePresentValidator(attributes)`
- **ctor** `requireNonNull(attributes, "Attributes in OnePresentValidator must not be null")`
- **method** `new StringBuilder("Exactly one of ")`
- **method** `boolean test(@Nonnull BuilderObjectHelper<?>[] objects)`  
  _static_
- **method** `boolean test(@Nonnull boolean[] readStatus)`  
  _static_
- **method** `boolean test(@Nonnull BuilderObjectHelper<?> objectHelper1, @Nonnull BuilderObjectHelper<?> objectHelper2)`  
  _static_
- **method** `boolean test(@Nonnull BuilderObjectHelper<?> objectHelper1, @Nonnull BuilderObjectHelper<?> objectHelper2, @Nonnull BuilderObjectHelper<?> objectHelper3)`  
  _static_
- **method** `OnePresentValidator withAttributes(String... attributes)`  
  _static_


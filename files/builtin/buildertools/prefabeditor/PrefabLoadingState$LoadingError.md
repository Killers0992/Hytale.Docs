# builtin/buildertools/prefabeditor/PrefabLoadingState$LoadingError.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/PrefabLoadingState$LoadingError.java`

## Types

### class `LoadingError`

```java
final class LoadingError extends Record /* */
```

#### Fields

- `String details`  
  _final_
- `Message message`
- `return message`
- `String translationKey`  
  _final_

#### Methods / Constructors

- **method** `String details()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **ctor** `if(this.details != null)`
- **method** `public LoadingError(@Nonnull String translationKey, @Nullable String details)`
- **method** `public LoadingError(@Nonnull String translationKey)`
- **ctor** `param("details", this.details)`
- **ctor** `this(translationKey, null)`
- **method** `Message toMessage()`  
  _public_
- **method** `String toString()`  
  _final_
- **ctor** `translation(this.translationKey)`
- **method** `String translationKey()`  
  _public_


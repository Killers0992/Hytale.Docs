# server/npc/asset/builder/BuilderCodecObjectHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderCodecObjectHelper.java`

## Types

### class `BuilderCodecObjectHelper`

```java
public class BuilderCodecObjectHelper
```

#### Fields

- `Class<?> classType`  
  _final_
- `Codec<T> codec`  
  _final_
- `Validator<T> validator`  
  _final_
- `T value`  
  _protected_

#### Methods / Constructors

- **ctor** `_processValidationResults()`
- **method** `T build()`  
  _public_
- **method** `public BuilderCodecObjectHelper(Class<?> classType, Codec<T> codec, Validator<T> validator)`
- **method** `Class<?> getClassType()`  
  _public_
- **method** `boolean hasValue()`  
  _public_
- **ctor** `if(this.validator != null)`
- **method** `void readConfig(@Nonnull JsonElement data, @Nonnull ExtraInfo extraInfo)`  
  _public_
- **ctor** `return(this.value != null)`


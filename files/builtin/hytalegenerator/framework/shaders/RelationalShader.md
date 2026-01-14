# builtin/hytalegenerator/framework/shaders/RelationalShader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/framework/shaders/RelationalShader.java`

## Types

### class `RelationalShader`

```java
public class RelationalShader implements Shader<T>
```

#### Fields

- `Shader<T> onMissingKey`  
  _final_
- `Shader<T>> relations`
- `return this`

#### Methods / Constructors

- **method** `RelationalShader<T> addRelation(@Nonnull T key, @Nonnull Shader<T> value)`  
  _public_
- **ctor** `put(key, value)`
- **method** `public RelationalShader(@Nonnull Shader<T> onMissingKey)`
- **method** `T shade(T current, long seed)`  
  _public_
- **ctor** `shade(current, seed)`
- **ctor** `shade(current, seed)`
- **method** `T shade(T current, long seedA, long seedB)`  
  _public_
- **ctor** `shade(current, seedA, seedB)`
- **ctor** `shade(current, seedA, seedB)`
- **method** `T shade(T current, long seedA, long seedB, long seedC)`  
  _public_
- **ctor** `shade(current, seedA, seedB, seedC)`
- **ctor** `shade(current, seedA, seedB, seedC)`
- **method** `String toString()`  
  _public_


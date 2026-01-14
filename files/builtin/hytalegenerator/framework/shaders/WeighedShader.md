# builtin/hytalegenerator/framework/shaders/WeighedShader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/framework/shaders/WeighedShader.java`

## Types

### class `WeighedShader`

```java
public class WeighedShader implements Shader<T>
```

#### Fields

- `WeightedMap<Shader<T>> childrenWeightedMap`  
  _final_
- `Random r`
- `SeedGenerator seedGenerator`  
  _private_
- `return this`
- `return this`

#### Methods / Constructors

- **ctor** `add(initialChild, weight)`
- **method** `WeighedShader<T> add(@Nonnull Shader<T> child, double weight)`  
  _public_
- **ctor** `add(child, weight)`
- **method** `new IllegalArgumentException("invalid weight")`
- **method** `new Random(seed)`
- **method** `new SeedGenerator(seed)`
- **method** `WeighedShader<T> setSeed(long seed)`  
  _public_
- **method** `T shade(T current, long seed)`  
  _public_
- **ctor** `shade(current, seed)`
- **method** `T shade(T current, long seedA, long seedB)`  
  _public_
- **method** `T shade(T current, long seedA, long seedB, long seedC)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `public WeighedShader(@Nonnull Shader<T> initialChild, double weight)`
- **method** `new WeightedMap(1)`


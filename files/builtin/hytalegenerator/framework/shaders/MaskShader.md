# builtin/hytalegenerator/framework/shaders/MaskShader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/framework/shaders/MaskShader.java`

## Types

### class `MaskShader`

```java
public class MaskShader implements Shader<T>
```

#### Fields

- `Shader<T> childShader`  
  _final_
- `Shader<T> childShader`  
  _private_
- `return current`
- `Predicate<T> mask`  
  _final_
- `Predicate<T> mask`  
  _private_
- `long seed`  
  _private_
- `SeedGenerator seedGenerator`  
  _private_
- `return this`
- `return this`
- `return this`

#### Methods / Constructors

- **method** `MaskShader<T> build()`  
  _public_
- **method** `Builder<T> builder(@Nonnull Class<T> dataType)`
- **method** `new IllegalStateException("incomplete builder")`
- **method** `private MaskShader(Predicate<T> mask, Shader<T> childShader, long seed)`
- **ctor** `nanoTime()`
- **method** `new SeedGenerator(seed)`
- **method** `T shade(T current, long seed)`  
  _public_
- **ctor** `shade(current, seed)`
- **method** `T shade(T current, long seedA, long seedB)`  
  _public_
- **method** `return shade(current, 0L)`
- **method** `T shade(T current, long seedA, long seedB, long seedC)`  
  _public_
- **method** `return shade(current, 0L)`
- **method** `String toString()`  
  _public_
- **method** `Builder<T> withChildShader(@Nonnull Shader<T> shader)`  
  _public_
- **method** `Builder<T> withMask(@Nonnull Predicate<T> mask)`  
  _public_
- **method** `Builder<T> withSeed(long seed)`  
  _public_

### class `Builder`

```java
static class Builder
```

#### Fields

- `Shader<T> childShader`  
  _private_
- `Predicate<T> mask`  
  _private_
- `long seed`  
  _private_
- `return this`
- `return this`
- `return this`

#### Methods / Constructors

- **method** `MaskShader<T> build()`  
  _public_
- **method** `new IllegalStateException("incomplete builder")`
- **ctor** `nanoTime()`
- **method** `Builder<T> withChildShader(@Nonnull Shader<T> shader)`  
  _public_
- **method** `Builder<T> withMask(@Nonnull Predicate<T> mask)`  
  _public_
- **method** `Builder<T> withSeed(long seed)`  
  _public_


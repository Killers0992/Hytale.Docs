# server/core/util/Config.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/Config.java`

## Types

### class `Config`

```java
public class Config
```

#### Fields

- `Config<T> c`
- `return c`
- `BuilderCodec<T> codec`  
  _final_
- `T config`  
  _private_
- `CompletableFuture<T> loadingConfig`  
  _private_
- `String name`  
  _final_
- `Path path`  
  _final_

#### Methods / Constructors

- **ctor** `completedFuture(this.config)`
- **ctor** `completedFuture(null)`
- **method** `public Config(@Nonnull Path path, String name, BuilderCodec<T> codec)`
- **method** `T get()`  
  _public_
- **ctor** `getDefaultValue()`
- **ctor** `if(this.loadingConfig != null)`
- **ctor** `if(this.loadingConfig != null)`
- **method** `new IllegalStateException("Config is not loaded")`
- **method** `new IllegalStateException("Config is not loaded")`
- **ctor** `join()`
- **method** `CompletableFuture<T> load()`  
  _public_
- **method** `Config<T> preloadedConfig(@Nonnull Path path, String name, BuilderCodec<T> codec, T config)`
- **ctor** `resolve(name + ".json")`
- **method** `CompletableFuture<Void> save()`  
  _public_


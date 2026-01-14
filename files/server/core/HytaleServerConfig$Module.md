# server/core/HytaleServerConfig$Module.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/HytaleServerConfig$Module.java`

## Types

### class `Module`

```java
public class Module
```

#### Fields

- `BuilderCodec<Module> BUILDER_CODEC`  
  _static_
- `BuilderCodec.Builder<Module> BUILDER_CODEC_BUILDER`  
  _static_
- `DocumentContainingCodec<Module> CODEC`  
  _final_
- `BsonDocument document`  
  _private_
- `Boolean enabled`  
  _private_
- `HytaleServerConfig hytaleServerConfig`  
  _transient_
- `Module> modules`

#### Methods / Constructors

- **ctor** `asDocument()`
- **method** `new BsonDocument()`
- **ctor** `build()`
- **method** `T decode(@Nonnull Codec<T> codec)`
- **method** `void encode(@Nonnull Codec<T> codec, @Nonnull T t)`
- **ctor** `get(this.document)`
- **method** `Optional<T> getData(@Nonnull KeyedCodec<T> keyedCodec)`
- **method** `T getDataNow(@Nonnull KeyedCodec<T> keyedCodec)`
- **method** `T getDataOrNull(@Nonnull KeyedCodec<T> keyedCodec)`
- **method** `BsonDocument getDocument()`  
  _public_
- **method** `Boolean getEnabled()`  
  _public_
- **method** `Module getModule(@Nonnull String moduleName)`  
  _public_
- **method** `Module> getModules()`
- **ctor** `getNow(this.document)`
- **ctor** `getOrNull(this.document)`
- **method** `boolean isEnabled(boolean def)`  
  _public_
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **method** `private Module(@Nonnull HytaleServerConfig hytaleServerConfig)`
- **method** `private Module()`
- **method** `void put(@Nonnull KeyedCodec<T> keyedCodec, T t)`
- **ctor** `put(this.document, t)`
- **method** `void setDocument(@Nonnull BsonDocument document)`  
  _public_
- **method** `void setEnabled(boolean enabled)`  
  _public_
- **method** `void setHytaleServerConfig(@Nonnull HytaleServerConfig hytaleServerConfig)`
- **method** `void setModules(@Nonnull Map<String, Module> modules)`  
  _public_
- **ctor** `unmodifiableMap(this.modules)`
- **ctor** `valueOf(enabled)`


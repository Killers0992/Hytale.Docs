# server/core/plugin/registry/CodecMapRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/plugin/registry/CodecMapRegistry.java`

## Types

### class `CodecMapRegistry`

```java
public class CodecMapRegistry extends Codec<? extends T>> /* */ implements IRegistry /* */ implements IRegistry /* */
```

#### Fields

- `C> mapCodec`
- `return this`
- `return this`
- `return this`
- `return this`
- `List<BooleanConsumer> unregister`  
  _final_

#### Methods / Constructors

- **method** `public Assets(List<BooleanConsumer> unregister, StringCodecMapCodec<T, C> mapCodec)`
- **method** `public CodecMapRegistry(List<BooleanConsumer> unregister, StringCodecMapCodec<T, C> mapCodec)`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `C> register(String id, Class<? extends T> aClass, C codec)`
- **method** `C> register(@Nonnull Priority priority, @Nonnull String id, Class<? extends T> aClass, C codec)`
- **method** `C> register(@Nonnull String id, Class<? extends T> aClass, BuilderCodec<? extends T> codec)`
- **ctor** `register(id, aClass, codec)`
- **method** `C> register(@Nonnull Priority priority, @Nonnull String id, Class<? extends T> aClass, BuilderCodec<? extends T> codec)`
- **ctor** `register(priority, id, aClass, codec)`
- **ctor** `remove(aClass)`
- **ctor** `remove(aClass)`
- **ctor** `remove(aClass)`
- **ctor** `remove(aClass)`
- **method** `void shutdown()`  
  _public_
- **ctor** `super(unregister, mapCodec)`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`

### class `Assets`

```java
static class Assets extends JsonAsset<?>, C extends Codec<? extends T>> /* */ extends CodecMapRegistry<T, C> /* */
```

#### Fields

- `return this`
- `return this`

#### Methods / Constructors

- **method** `public Assets(List<BooleanConsumer> unregister, StringCodecMapCodec<T, C> mapCodec)`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `C> register(@Nonnull String id, Class<? extends T> aClass, BuilderCodec<? extends T> codec)`
- **ctor** `register(id, aClass, codec)`
- **method** `C> register(@Nonnull Priority priority, @Nonnull String id, Class<? extends T> aClass, BuilderCodec<? extends T> codec)`
- **ctor** `register(priority, id, aClass, codec)`
- **ctor** `remove(aClass)`
- **ctor** `remove(aClass)`
- **ctor** `super(unregister, mapCodec)`
- **ctor** `unlock()`
- **ctor** `unlock()`


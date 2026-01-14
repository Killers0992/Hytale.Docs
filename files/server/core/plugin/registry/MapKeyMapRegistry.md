# server/core/plugin/registry/MapKeyMapRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/plugin/registry/MapKeyMapRegistry.java`

## Types

### class `MapKeyMapRegistry`

```java
public class MapKeyMapRegistry implements IRegistry /* */
```

#### Fields

- `MapKeyMapCodec<V> mapCodec`  
  _final_
- `return this`
- `List<BooleanConsumer> unregister`  
  _final_

#### Methods / Constructors

- **ctor** `lock()`
- **method** `public MapKeyMapRegistry(List<BooleanConsumer> unregister, MapKeyMapCodec<V> mapCodec)`
- **method** `MapKeyMapRegistry<V> register(@Nonnull Class<T> tClass, @Nonnull String id, @Nonnull Codec<T> codec)`
- **ctor** `register(tClass, id, codec)`
- **method** `void shutdown()`  
  _public_
- **ctor** `unlock()`
- **ctor** `unregister(tClass)`


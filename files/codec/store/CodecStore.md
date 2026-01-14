# codec/store/CodecStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/store/CodecStore.java`

## Types

### class `CodecStore`

```java
public class CodecStore
```

#### Fields

- `Codec<T> codec`
- `return codec`
- `return codec`
- `Codec<?>> codecs`
- `Supplier<Codec<?>>> codecSuppliers`
- `CodecStore parent`  
  _final_
- `CodecStore STATIC`  
  _final_
- `Supplier<Codec<?>> supplier`

#### Methods / Constructors

- **method** `new CodecStore()`
- **method** `public CodecStore()`
- **method** `public CodecStore(CodecStore parent)`
- **ctor** `get(key)`
- **ctor** `get(key)`
- **ctor** `get()`
- **method** `Codec<T> getCodec(CodecKey<T> key)`
- **ctor** `put(key, codec)`
- **ctor** `put(key, supplier)`
- **method** `void putCodec(CodecKey<T> key, Codec<T> codec)`
- **method** `void putCodecSupplier(CodecKey<T> key, Supplier<Codec<T>> supplier)`
- **ctor** `remove(key)`
- **ctor** `remove(key)`
- **method** `Codec<?> removeCodec(CodecKey<T> key)`
- **method** `Supplier<Codec<?>> removeCodecSupplier(CodecKey<T> key)`


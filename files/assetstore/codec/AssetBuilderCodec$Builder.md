# assetstore/codec/AssetBuilderCodec$Builder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/codec/AssetBuilderCodec$Builder.java`

## Types

### class `Builder`

```java
public class Builder extends JsonAsset<K>> /* */ extends BuilderCodec.BuilderBase<T, AssetBuilderCodec.Builder<K, T>> /* */
```

#### Fields

- `AssetExtraInfo.Data data`
- `AssetExtraInfo.Data data`
- `AssetExtraInfo.Data data`
- `AssetExtraInfo.Data data`
- `AssetExtraInfo.Data> dataGetter`
- `AssetExtraInfo.Data> dataSetter`
- `KeyedCodec<K> idCodec`  
  _final_
- `K> idSetter`
- `AssetExtraInfo.Data parentData`
- `AssetExtraInfo.Data parentData`

#### Methods / Constructors

- **ctor** `add()`
- **ctor** `add()`
- **ctor** `apply(t)`
- **ctor** `apply(t)`
- **ctor** `apply(parent)`
- **ctor** `apply(t)`
- **ctor** `apply(t)`
- **ctor** `apply(parent)`
- **method** `T> build()`
- **method** `public Builder(Class<T> tClass, Supplier<T> supplier, Codec<K> idCodec, BiConsumer<T, K> idSetter, Function<T, K> idGetter, BiConsumer<T, AssetExtraInfo.Data> dataSetter, @Nonnull Function<T, AssetExtraInfo.Data> dataGetter)`
- **method** `public Builder(Class<T> tClass, Supplier<T> supplier, BuilderCodec<? super T> parentCodec, Codec<K> idCodec, BiConsumer<T, K> idSetter, Function<T, K> idGetter, BiConsumer<T, AssetExtraInfo.Data> dataSetter, @Nonnull Function<T, AssetExtraInfo.Data> dataGetter)`
- **ctor** `if(data != null && parentData != null)`
- **ctor** `if(data != null && parentData != null)`
- **method** `new KeyedCodec("Id", idCodec)`
- **method** `new KeyedCodec("Id", idCodec)`
- **ctor** `super(tClass, supplier)`
- **ctor** `super(tClass, supplier, parentCodec)`


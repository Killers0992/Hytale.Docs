# assetstore/AssetStore$Builder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/AssetStore$Builder.java`

## Types

### class `Builder`

```java
abstract class Builder extends JsonAssetWithMap<K, M>, M extends AssetMap<K, T>, B extends AssetStore.Builder<K, T, M, B>> /* */
```

#### Fields

- `M assetMap`  
  _final_
- `T> codec`
- `String extension`  
  _protected_
- `JsonAsset<?>> idProvider`
- `Predicate<T> isUnknown`  
  _protected_
- `Class<K> kClass`  
  _final_
- `K> keyFunction`
- `JsonAsset<?>>> loadsAfter`
- `JsonAsset<?>>> loadsBefore`
- `String path`  
  _protected_
- `List<T> preAddedAssets`  
  _protected_
- `T> replaceOnRemove`
- `Class<T> tClass`  
  _final_
- `boolean unmodifiable`  
  _protected_

#### Methods / Constructors

- **ctor** `addAll(this.loadsAfter, clazz)`
- **ctor** `addAll(this.loadsBefore, clazz)`
- **ctor** `addAll(list)`
- **method** `M> build()`
- **method** `public Builder(Class<K> kClass, Class<T> tClass, M assetMap)`
- **method** `new IllegalArgumentException("Extension must start with '.' and have at least one character after")`
- **method** `B loadsAfter(Class<? extends JsonAsset<?>>... clazz)`  
  _final_
- **method** `B loadsBefore(Class<? extends JsonAsset<?>>... clazz)`  
  _final_
- **method** `B preLoadAssets(@Nonnull List<T> list)`  
  _public_
- **ctor** `requireNonNull(kClass, "key class can't be null!")`
- **ctor** `requireNonNull(tClass, "asset class can't be null!")`
- **ctor** `requireNonNull(path, "path can't be null!")`
- **ctor** `requireNonNull(extension, "extension can't be null!")`
- **ctor** `requireNonNull(codec, "codec can't be null!")`
- **ctor** `requireNonNull(keyFunction, "keyFunction can't be null!")`
- **ctor** `requireNonNull(isUnknown, "isUnknown can't be null!")`
- **ctor** `requireNonNull(replaceOnRemove, "replaceOnRemove can't be null!")`
- **method** `B setCodec(AssetCodec<K, T> codec)`  
  _public_
- **method** `B setExtension(@Nonnull String extension)`  
  _public_
- **method** `B setIdProvider(Class<? extends JsonAsset<?>> provider)`  
  _public_
- **method** `B setIsUnknown(Predicate<T> isUnknown)`  
  _public_
- **method** `B setKeyFunction(Function<T, K> keyFunction)`  
  _public_
- **method** `B setPath(String path)`  
  _public_
- **method** `B setReplaceOnRemove(Function<K, T> replaceOnRemove)`  
  _public_
- **method** `B unmodifiable()`  
  _public_


# server/core/meta/IMetaRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/meta/IMetaRegistry.java`

## Types

### interface `IMetaRegistry`

```java
public interface IMetaRegistry
```

#### Methods / Constructors

- **method** `void accept(MetaKey<T> param1MetaKey, T param1T)`
- **method** `void forEachMetaEntry(IMetaStore<K> paramIMetaStore, MetaEntryConsumer paramMetaEntryConsumer)`
- **method** `PersistentMetaKey<?> getMetaKeyForCodecKey(String paramString)`
- **method** `T newMetaObject(MetaKey<T> paramMetaKey, K paramK)`
- **method** `MetaKey<T> registerMetaObject(Function<K, T> paramFunction, boolean paramBoolean, String paramString, Codec<T> paramCodec)`
- **method** `MetaKey<T> registerMetaObject(Function<K, T> supplier, String keyName, Codec<T> codec)`
- **method** `return registerMetaObject(supplier, true, keyName, codec)`
- **method** `MetaKey<T> registerMetaObject(Function<K, T> supplier)`
- **method** `return registerMetaObject(supplier, false, null, null)`
- **method** `MetaKey<T> registerMetaObject()`
- **method** `return registerMetaObject(parent -> null)`

### interface `MetaEntryConsumer`

```java
static interface MetaEntryConsumer
```

#### Methods / Constructors

- **method** `void accept(MetaKey<T> param1MetaKey, T param1T)`


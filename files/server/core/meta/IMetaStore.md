# server/core/meta/IMetaStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/meta/IMetaStore.java`

## Types

### interface `IMetaStore`

```java
public interface IMetaStore
```

#### Methods / Constructors

- **method** `void accept(int param1Int, T param1T)`
- **method** `boolean consumeMetaStoreDirty()`  
  _default_
- **ctor** `consumeMetaStoreDirty()`
- **method** `void forEachMetaObject(MetaEntryConsumer consumer)`  
  _default_
- **ctor** `forEachMetaObject(consumer)`
- **method** `T getIfPresentMetaObject(MetaKey<T> key)`
- **ctor** `getIfPresentMetaObject(key)`
- **method** `T getMetaObject(MetaKey<T> key)`
- **ctor** `getMetaObject(key)`
- **method** `IMetaStoreImpl<K> getMetaStore()`
- **method** `boolean hasMetaObject(MetaKey<?> key)`  
  _default_
- **ctor** `hasMetaObject(key)`
- **method** `void markMetaStoreDirty()`  
  _default_
- **ctor** `markMetaStoreDirty()`
- **method** `T putMetaObject(MetaKey<T> key, T obj)`
- **ctor** `putMetaObject(key, obj)`
- **method** `T removeMetaObject(MetaKey<T> key)`
- **ctor** `removeMetaObject(key)`
- **method** `T removeSerializedMetaObject(MetaKey<T> key)`
- **ctor** `removeSerializedMetaObject(key)`

### interface `MetaEntryConsumer`

```java
static interface MetaEntryConsumer
```

#### Methods / Constructors

- **method** `void accept(int param1Int, T param1T)`


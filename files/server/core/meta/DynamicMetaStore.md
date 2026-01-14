# server/core/meta/DynamicMetaStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/meta/DynamicMetaStore.java`

## Types

### class `DynamicMetaStore`

```java
public class DynamicMetaStore extends AbstractMetaStore<K> /* */
```

#### Fields

- `DynamicMetaStore<K> clone`
- `return clone`
- `Int2ObjectMap.Entry entry`
- `Int2ObjectMap<Object> map`  
  _final_
- `T o`
- `return o`
- `ObjectIterator<Int2ObjectMap.Entry> objectIterator`

#### Methods / Constructors

- **method** `DynamicMetaStore<K> clone(K parent)`  
  _public_
- **method** `void copyFrom(@Nonnull DynamicMetaStore<K> other)`  
  _public_
- **method** `public DynamicMetaStore(K parent, IMetaRegistry<K> registry)`
- **method** `public DynamicMetaStore(K parent, IMetaRegistry<K> registry, boolean bypassEncodedCache)`
- **method** `new DynamicMetaStore(parent, this.registry)`
- **method** `void forEachMetaObject(@Nonnull IMetaStore.MetaEntryConsumer consumer)`  
  _public_
- **method** `T get0(@Nonnull MetaKey<T> key)`
- **ctor** `get0(key)`
- **method** `return get0(key)`
- **method** `T getIfPresentMetaObject(@Nonnull MetaKey<T> key)`
- **method** `T getMetaObject(@Nonnull MetaKey<T> key)`
- **method** `boolean hasMetaObject(@Nonnull MetaKey<?> key)`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(o == null)`
- **method** `new IllegalArgumentException("Wrong registry used in `copyFrom`.")`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `iterator()`
- **ctor** `markMetaStoreDirty()`
- **ctor** `markMetaStoreDirty()`
- **ctor** `markMetaStoreDirty()`
- **ctor** `markMetaStoreDirty()`
- **ctor** `next()`
- **method** `T putMetaObject(@Nonnull MetaKey<T> key, T obj)`
- **method** `T removeMetaObject(@Nonnull MetaKey<T> key)`
- **method** `return removeMetaObject(key)`
- **method** `T removeSerializedMetaObject(MetaKey<T> key)`
- **ctor** `super(parent, registry, bypassEncodedCache)`
- **ctor** `this(parent, registry, false)`


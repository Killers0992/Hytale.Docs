# server/core/meta/ArrayMetaStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/meta/ArrayMetaStore.java`

## Types

### class `ArrayMetaStore`

```java
public class ArrayMetaStore extends AbstractMetaStore<K>
```

#### Fields

- `Object[] arr`
- `Object[] array`  
  _private_
- `return false`
- `int i`
- `int id`
- `int id`
- `int id`
- `Object NO_ENTRY`  
  _final_
- `return null`
- `return null`
- `return null`
- `Object o`
- `T obj`
- `return obj`
- `T oldObj`
- `T oldObj`
- `T oldObj`
- `T t`
- `return t`

#### Methods / Constructors

- **ctor** `accept(i, o)`
- **ctor** `arraycopy(this.array, 0, arr, 0, this.array.length)`
- **method** `public ArrayMetaStore(K parent, IMetaRegistry<K> registry)`
- **method** `public ArrayMetaStore(K parent, IMetaRegistry<K> registry, boolean bypassEncodedCache)`
- **ctor** `decodeOrNewMetaObject(key)`
- **ctor** `decodeOrNewMetaObject(key)`
- **ctor** `emptyArray()`
- **ctor** `fill(arr, this.array.length, arr.length, NO_ENTRY)`
- **ctor** `for(int i = 0; i < this.array.length; i++)`
- **method** `void forEachMetaObject(@Nonnull IMetaStore.MetaEntryConsumer consumer)`  
  _public_
- **method** `T get0(@Nonnull MetaKey<T> key)`
- **ctor** `get0(key)`
- **ctor** `get0(key)`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getId()`
- **method** `T getIfPresentMetaObject(@Nonnull MetaKey<T> key)`
- **method** `T getMetaObject(@Nonnull MetaKey<T> key)`
- **method** `boolean hasMetaObject(@Nonnull MetaKey<?> key)`  
  _public_
- **ctor** `if(id >= this.array.length)`
- **ctor** `if(obj == NO_ENTRY)`
- **ctor** `if(id >= this.array.length)`
- **ctor** `markMetaStoreDirty()`
- **ctor** `markMetaStoreDirty()`
- **method** `new Object()`
- **method** `T putMetaObject(@Nonnull MetaKey<T> key, T obj)`
- **method** `T removeMetaObject(@Nonnull MetaKey<T> key)`
- **method** `return removeMetaObject(key)`
- **method** `T removeSerializedMetaObject(@Nonnull MetaKey<T> key)`
- **ctor** `resizeArray(t, id)`
- **ctor** `resizeArray(obj, id)`
- **method** `void resizeArray(T obj, int id)`
- **ctor** `return(this.array[id] != NO_ENTRY)`
- **ctor** `super(parent, registry, bypassEncodedCache)`
- **ctor** `this(parent, registry, false)`


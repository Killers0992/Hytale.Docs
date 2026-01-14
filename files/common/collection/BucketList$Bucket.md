# common/collection/BucketList$Bucket.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/collection/BucketList$Bucket.java`

## Types

### class `Bucket`

```java
public class Bucket
```

#### Fields

- `BucketItem<E>[] bucketItems`  
  _protected_
- `int i`
- `boolean isEmpty`  
  _protected_
- `boolean isUnsorted`  
  _protected_
- `int size`  
  _protected_
- `BucketItem[] sortBuffer`

#### Methods / Constructors

- **method** `void add(@Nonnull BucketItem<E> item)`  
  _public_
- **ctor** `apply(this.size)`
- **ctor** `arraycopy(this.bucketItems, 0, sortBuffer, 0, this.size)`
- **method** `public Bucket(int initialBucketArraySize)`
- **method** `void clear(@Nonnull BucketItemPool<E> pool)`  
  _public_
- **ctor** `deallocate(this.bucketItems, this.size)`
- **ctor** `for(int i = 0; i < this.size;)`
- **method** `BucketItem<E>[] getItems()`  
  _public_
- **method** `boolean isEmpty()`  
  _public_
- **method** `boolean isUnsorted()`  
  _public_
- **method** `int size()`  
  _public_
- **method** `void sort(@Nonnull BucketList.SortBufferProvider sortBufferProvider)`  
  _public_


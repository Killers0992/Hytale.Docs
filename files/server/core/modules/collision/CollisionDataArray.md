# server/core/modules/collision/CollisionDataArray.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/CollisionDataArray.java`

## Types

### class `CollisionDataArray`

```java
public class CollisionDataArray
```

#### Fields

- `List<T> array`  
  _final_
- `int count`
- `< count`
- `< count`
- `Consumer<T> dispose`  
  _final_
- `List<T> freeList`  
  _final_
- `int head`  
  _private_
- `int i`
- `int i`
- `int index`
- `int last`
- `T result`
- `return result`
- `Supplier<T> supplier`  
  _final_
- `T value`
- `T value`

#### Methods / Constructors

- **ctor** `accept(value)`
- **ctor** `add(result)`
- **ctor** `add(value)`
- **ctor** `add(value)`
- **method** `T alloc()`  
  _public_
- **ctor** `clear()`
- **method** `public CollisionDataArray(Supplier<T> supplier, Consumer<T> dispose, List<T> freeList)`
- **ctor** `for(int i = 0; i < count; i++)`
- **ctor** `for(int i = 0; i < count; i++)`
- **method** `T forgetFirst()`  
  _public_
- **ctor** `get()`
- **ctor** `get(last)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **method** `T get(int i)`  
  _public_
- **ctor** `get(this.head + i)`
- **method** `int getCount()`  
  _public_
- **method** `T getFirst()`  
  _public_
- **method** `return getFirst()`
- **ctor** `if(count > 0)`
- **ctor** `if(this.dispose != null)`
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **method** `new ObjectArrayList()`
- **ctor** `remove(last)`
- **method** `void remove(int l)`  
  _public_
- **ctor** `remove(index)`
- **ctor** `requireNonNull(supplier, "Must provide supplier for CollisionDataArray")`
- **method** `void reset()`  
  _public_
- **ctor** `size()`
- **method** `int size()`  
  _public_
- **method** `void sort(Comparator<? super T> comparator)`  
  _public_
- **ctor** `sort(comparator)`


# server/core/modules/collision/BlockTracker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/BlockTracker.java`

## Types

### class `BlockTracker`

```java
public class BlockTracker implements IBlockTracker /* */
```

#### Fields

- `int ALLOC_SIZE`  
  _final_
- `int count`  
  _protected_
- `return false`
- `int i`
- `int i`
- `return i`
- `int i`
- `int index`
- `int NOT_FOUND`  
  _final_
- `Vector3i[] positions`  
  _protected_
- `return true`
- `Vector3i v`
- `Vector3i v`
- `Vector3i v`

#### Methods / Constructors

- **ctor** `alloc()`
- **method** `void alloc()`  
  _protected_
- **ctor** `arraycopy(this.positions, index + 1, this.positions, index, this.count - index)`
- **method** `public BlockTracker()`
- **ctor** `copyOf(this.positions, this.positions.length + 4)`
- **ctor** `for(int i = 0; i < this.positions.length; i++)`
- **ctor** `for(int i = this.count - 1; i >= 0; i--)`
- **method** `int getCount()`  
  _public_
- **ctor** `getIndex(x, y, z)`
- **method** `int getIndex(int x, int y, int z)`  
  _public_
- **method** `Vector3i getPosition(int index)`  
  _public_
- **ctor** `if(this.count >= this.positions.length)`
- **method** `new IllegalStateException("Calling untrack on empty tracker")`
- **method** `boolean isTracked(int x, int y, int z)`  
  _public_
- **method** `void reset()`  
  _public_
- **method** `boolean track(int x, int y, int z)`  
  _public_
- **ctor** `trackNew(x, y, z)`
- **method** `void trackNew(int x, int y, int z)`  
  _public_
- **method** `void untrack(int x, int y, int z)`  
  _public_
- **ctor** `untrack(index)`
- **method** `void untrack(int index)`  
  _public_
- **method** `new Vector3i()`
- **method** `new Vector3i()`


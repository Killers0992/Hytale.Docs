# server/core/modules/collision/CollisionTracker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/CollisionTracker.java`

## Types

### class `CollisionTracker`

```java
public class CollisionTracker extends BlockTracker /* */
```

#### Fields

- `BlockData block`
- `BlockData[] blockData`  
  _protected_
- `BlockContactData coll`
- `BlockContactData[] contactData`  
  _protected_
- `BlockContactData data`
- `return data`
- `return false`
- `int i`
- `int i`
- `int i`
- `int index`
- `int length`
- `int newLength`
- `< newLength`
- `return null`
- `return true`

#### Methods / Constructors

- **method** `void alloc()`  
  _protected_
- **ctor** `alloc()`
- **ctor** `arraycopy(this.blockData, index + 1, this.blockData, index, length)`
- **ctor** `arraycopy(this.contactData, index + 1, this.contactData, index, length)`
- **ctor** `assign(blockData)`
- **ctor** `assign(contactData)`
- **method** `new BlockContactData()`
- **method** `new BlockContactData()`
- **method** `new BlockData()`
- **method** `new BlockData()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `public CollisionTracker()`
- **ctor** `copyOf(this.blockData, newLength)`
- **ctor** `copyOf(this.contactData, newLength)`
- **ctor** `for(int i = 0; i < 4; i++)`
- **ctor** `for(int i = 0; i < this.count; i++)`
- **ctor** `for(int i = this.count; i < newLength; i++)`
- **method** `BlockData getBlockData(int index)`  
  _public_
- **method** `BlockContactData getContactData(int index)`  
  _public_
- **method** `BlockContactData getContactData(int x, int y, int z)`  
  _public_
- **ctor** `getIndex(x, y, z)`
- **ctor** `if(this.count == 0)`
- **method** `void reset()`  
  _public_
- **ctor** `reset()`
- **method** `boolean track(int x, int y, int z, @Nonnull BlockContactData contactData, @Nonnull BlockData blockData)`  
  _public_
- **ctor** `trackNew(x, y, z, contactData, blockData)`
- **method** `BlockContactData trackNew(int x, int y, int z, @Nonnull BlockContactData contactData, @Nonnull BlockData blockData)`  
  _public_
- **ctor** `trackNew(x, y, z)`
- **method** `void untrack(int index)`  
  _public_
- **ctor** `untrack(index)`


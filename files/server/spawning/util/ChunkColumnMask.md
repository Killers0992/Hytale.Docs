# server/spawning/util/ChunkColumnMask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/util/ChunkColumnMask.java`

## Types

### class `ChunkColumnMask`

```java
public class ChunkColumnMask
```

#### Fields

- `BitSet columns`  
  _final_
- `int COLUMNS`  
  _final_

#### Methods / Constructors

- **method** `new BitSet(1024)`
- **method** `int cardinality()`  
  _public_
- **ctor** `cardinality()`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **method** `void clear(int x, int z)`  
  _public_
- **method** `void clear(int index)`  
  _public_
- **ctor** `clear(index & 0x3FF)`
- **method** `void copyFrom(@Nonnull ChunkColumnMask src)`  
  _public_
- **ctor** `copyValues(src.columns, this.columns)`
- **method** `boolean get(int x, int z)`  
  _public_
- **method** `boolean get(int index)`  
  _public_
- **ctor** `get(index & 0x3FF)`
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **method** `int nextClearBit(int fromIndex)`  
  _public_
- **ctor** `nextClearBit(fromIndex & 0x3FF)`
- **method** `int nextSetBit(int fromIndex)`  
  _public_
- **ctor** `nextSetBit(fromIndex & 0x3FF)`
- **method** `int previousClearBit(int fromIndex)`  
  _public_
- **ctor** `previousClearBit(fromIndex & 0x3FF)`
- **method** `int previousSetBit(int fromIndex)`  
  _public_
- **ctor** `previousSetBit(fromIndex & 0x3FF)`
- **method** `void set()`  
  _public_
- **ctor** `set(0, 1024)`
- **method** `void set(int x, int z)`  
  _public_
- **method** `void set(int x, int z, boolean value)`  
  _public_
- **method** `void set(int bitIndex)`  
  _public_
- **ctor** `set(bitIndex & 0x3FF)`


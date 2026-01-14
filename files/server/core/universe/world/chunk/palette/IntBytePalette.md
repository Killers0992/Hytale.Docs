# server/core/universe/world/chunk/palette/IntBytePalette.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/palette/IntBytePalette.java`

## Types

### class `IntBytePalette`

```java
public class IntBytePalette
```

#### Fields

- `BitFieldArr array`  
  _final_
- `ByteBuf buf`
- `byte[] bytes`
- `byte[] bytes`
- `short count`  
  _private_
- `short i`
- `return i`
- `int i`
- `int i`
- `int i`
- `short id`
- `int index`
- `IntBytePalette intBytePalette`
- `int k`
- `int[] keys`  
  _private_
- `int[] keys`
- `Lock keysLock`  
  _final_
- `int length`
- `int LENGTH`  
  _final_
- `short newId`
- `short oldId`
- `return true`

#### Methods / Constructors

- **ctor** `arraycopy(this.keys, 0, keys, 0, this.keys.length)`
- **ctor** `arraycopy(other.keys, 0, this.keys, 0, this.keys.length)`
- **method** `new BitFieldArr(10, 1024)`
- **ctor** `buffer()`
- **ctor** `contains(key)`
- **ctor** `contains(key)`
- **ctor** `contains(key)`
- **ctor** `contains(key)`
- **method** `short contains(int key)`  
  _public_
- **method** `void copyFrom(@Nonnull IntBytePalette other)`  
  _public_
- **ctor** `copyFrom(other.array)`
- **method** `void deserialize(@Nonnull ByteBuf dis)`  
  _public_
- **ctor** `for(int i = 0; i < this.array.getLength()`
- **ctor** `for(int i = 0; i < this.count; i++)`
- **ctor** `for(int i = 0; i < this.count; i++)`
- **method** `int get(int x, int z)`  
  _public_
- **ctor** `get()`
- **ctor** `getBytesRelease(buf)`
- **ctor** `if(id >= 1024)`
- **ctor** `if(id >= 0)`
- **ctor** `if(oldId >= 1024)`
- **ctor** `if(oldId >= 0)`
- **ctor** `if(newId >= 1024)`
- **ctor** `if(newId >= this.keys.length)`
- **ctor** `if(k == key)`
- **ctor** `if(i != index)`
- **ctor** `if(this.count == 0)`
- **method** `new IllegalArgumentException("Can't have more than 32767")`
- **ctor** `indexColumn(x, z)`
- **method** `public IntBytePalette()`
- **method** `public IntBytePalette(int aDefault)`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `optimize(index)`
- **ctor** `optimize(index)`
- **ctor** `optimize(index)`
- **method** `void optimize()`  
  _public_
- **ctor** `optimize(-1)`
- **method** `void optimize(int index)`  
  _private_
- **ctor** `readBytes(bytes)`
- **ctor** `readIntLE()`
- **ctor** `readIntLE()`
- **ctor** `readShortLE()`
- **method** `new ReentrantLock()`
- **method** `void serialize(@Nonnull ByteBuf dos)`  
  _public_
- **method** `byte[] serialize()`  
  _public_
- **ctor** `serialize(buf)`
- **method** `boolean set(int x, int z, int key)`  
  _public_
- **ctor** `set(index, id)`
- **ctor** `set(index, oldId)`
- **ctor** `set(index, newId)`
- **ctor** `set(bytes)`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `writeBytes(bytes)`
- **ctor** `writeIntLE(this.keys[i])`
- **ctor** `writeIntLE(bytes.length)`
- **ctor** `writeShortLE(this.count)`


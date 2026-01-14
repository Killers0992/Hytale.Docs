# server/core/universe/world/chunk/environment/EnvironmentChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/environment/EnvironmentChunk.java`

## Types

### class `EnvironmentChunk`

```java
public class EnvironmentChunk implements Component<ChunkStore> /* */
```

#### Fields

- `ByteBuf buf`
- `ByteBuf buf`
- `ByteBuf buf`
- `EnvironmentChunk chunk`
- `return chunk`
- `BuilderCodec<EnvironmentChunk> CODEC`  
  _final_
- `EnvironmentColumn column`
- `EnvironmentColumn column`
- `EnvironmentColumn column`
- `EnvironmentColumn[] columns`  
  _final_
- `int count`
- `Int2LongMap counts`  
  _final_
- `Int2LongMap.Entry entry`
- `Environment environment`
- `int environmentId`
- `int environmentId`
- `return false`
- `return false`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int id`
- `Int2IntOpenHashMap int2IntOpenHashMap`
- `String key`
- `String key`
- `int mappingCount`
- `< mappingCount`
- `int maxY`
- `int minY`
- `ObjectIterator<Int2LongMap.Entry> objectIterator`
- `long oldCount`
- `long oldCount`
- `int oldInternalId`
- `int serialId`
- `return true`
- `return true`
- `int x`

#### Methods / Constructors

- **ctor** `buffer()`
- **ctor** `buffer()`
- **ctor** `build()`
- **ctor** `catch(Throwable t)`
- **ctor** `clear()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `boolean contains(int environmentId)`  
  _public_
- **ctor** `containsKey(environmentId)`
- **ctor** `copyFrom(this.columns[i])`
- **ctor** `createIfNotExist(environmentId)`
- **ctor** `createIfNotExist(environmentId)`
- **method** `void createIfNotExist(int environmentId)`  
  _private_
- **ctor** `decrementBlockCount(id, count)`
- **ctor** `decrementBlockCount(oldInternalId, 1L)`
- **method** `boolean decrementBlockCount(int environmentId, long count)`  
  _private_
- **method** `void deserialize(@Nonnull byte[] bytes)`  
  _private_
- **method** `public EnvironmentChunk()`
- **method** `public EnvironmentChunk(int defaultId)`
- **method** `new EnvironmentChunk()`
- **method** `new EnvironmentColumn(defaultId)`
- **ctor** `for(int i = 0; i < this.columns.length; i++)`
- **ctor** `for(int i = 0; i < this.columns.length; i++)`
- **ctor** `for(int i = 0; i < this.columns.length; i++)`
- **ctor** `for(i = 0; i < mappingCount; i++)`
- **ctor** `for(i = 0; i < this.columns.length; i++)`
- **ctor** `for(int x = 0; x < column.size()`
- **ctor** `for(int i = 0; i < this.columns.length; i++)`
- **ctor** `for(int i = 0; i < this.columns.length; i++)`
- **method** `int get(int x, int y, int z)`  
  _public_
- **ctor** `get(y)`
- **method** `EnvironmentColumn get(int x, int z)`  
  _public_
- **ctor** `get(minY)`
- **ctor** `get(y)`
- **ctor** `get(internalId)`
- **ctor** `get(environmentId)`
- **ctor** `getAsset(environmentId)`
- **ctor** `getBytesRelease(buf)`
- **ctor** `getBytesRelease(buf)`
- **method** `EnvironmentChunk> getComponentType()`
- **ctor** `getEnvironmentChunkComponentType()`
- **ctor** `getId()`
- **ctor** `getIndexOrUnknown(key, "Failed to find environment '%s' when deserializing environment chunk", new Object[] { key })`
- **ctor** `getIntKey()`
- **ctor** `getMax(minY)`
- **ctor** `hasNext()`
- **method** `int idx(int x, int z)`  
  _static_
- **ctor** `if(environmentId != oldInternalId)`
- **ctor** `if(oldCount <= count)`
- **ctor** `incrementBlockCount(environmentId, 2147483647)`
- **ctor** `incrementBlockCount(environmentId)`
- **method** `void incrementBlockCount(int internalId)`  
  _private_
- **method** `void incrementBlockCount(int internalId, int count)`  
  _private_
- **ctor** `indexColumn(x, z)`
- **method** `new Int2IntOpenHashMap(mappingCount)`
- **method** `new Int2LongOpenHashMap()`
- **ctor** `iterator()`
- **ctor** `mergeLong(internalId, 1L, Long::sum)`
- **ctor** `next()`
- **ctor** `put(environmentId, 0L)`
- **ctor** `put(internalId, oldCount + count)`
- **ctor** `put(environmentId, oldCount - count)`
- **ctor** `put(serialId, environmentId)`
- **ctor** `put(environmentId, 0L)`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readUTF(buf)`
- **ctor** `release()`
- **ctor** `remove(environmentId)`
- **method** `byte[] serialize()`  
  _private_
- **method** `byte[] serializeProtocol()`  
  _public_
- **ctor** `serializeProtocol(buf)`
- **ctor** `set(environmentId)`
- **ctor** `set(environmentId)`
- **method** `boolean set(int x, int y, int z, int environmentId)`  
  _public_
- **ctor** `set(y, environmentId)`
- **method** `void setColumn(int x, int z, int environmentId)`  
  _public_
- **ctor** `sneakyThrow(t)`
- **ctor** `this(0)`
- **method** `void trim()`  
  _public_
- **ctor** `trim()`
- **ctor** `while(maxY < Integer.MAX_VALUE)`
- **ctor** `wrappedBuffer(bytes)`
- **ctor** `writeInt(environmentId)`
- **ctor** `writeUTF(buf, key)`


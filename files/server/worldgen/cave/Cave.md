# server/worldgen/cave/Cave.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/Cave.java`

## Types

### class `Cave`

```java
public class Cave
```

#### Fields

- `CaveNode[] array`
- `WorldBounds bounds`  
  _final_
- `CaveType caveType`  
  _final_
- `Long2ObjectMap<CaveNode[]> chunkNodeMap`  
  _private_
- `Long2ObjectMap.Entry<List<CaveNode>> entry`
- `int nodeCount`  
  _private_
- `List<CaveNode> nodes`
- `ObjectIterator<Long2ObjectMap.Entry<List<CaveNode>>> objectIterator`
- `Comparator<CaveNode> ORDER`  
  _final_
- `Long2ObjectMap<List<CaveNode>> rawChunkNodeMap`  
  _private_

#### Methods / Constructors

- **ctor** `add(element)`
- **method** `void addNode(@Nonnull CaveNode element)`  
  _public_
- **method** `public Cave(CaveType caveType)`
- **ctor** `compile()`
- **method** `void compile()`  
  _public_
- **ctor** `compileNodeMap()`
- **method** `void compileNodeMap()`  
  _private_
- **method** `boolean contains(long chunkIndex)`  
  _public_
- **ctor** `containsKey(chunkIndex)`
- **ctor** `get(chunk)`
- **ctor** `get(chunkIndex)`
- **method** `WorldBounds getBounds()`  
  _public_
- **method** `CaveNode[] getCaveNodes(long chunkIndex)`  
  _public_
- **method** `CaveType getCaveType()`  
  _public_
- **method** `long getNodeCount()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(nodes == null)`
- **ctor** `iterator()`
- **method** `new Long2ObjectOpenHashMap()`
- **method** `new Long2ObjectOpenHashMap()`
- **ctor** `next()`
- **ctor** `toArray(x$0 -> new CaveNode[x$0])`
- **method** `String toString()`  
  _public_
- **method** `new WorldBounds()`


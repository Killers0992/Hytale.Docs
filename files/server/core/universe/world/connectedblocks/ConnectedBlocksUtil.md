# server/core/universe/world/connectedblocks/ConnectedBlocksUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/connectedblocks/ConnectedBlocksUtil.java`

## Types

### class `ConnectedBlocksUtil`

```java
public class ConnectedBlocksUtil
```

### class `QueueEntry`

```java
final class QueueEntry extends Record
```

#### Fields

- `BlockType additionalBlock`
- `int additionalBlockId`
- `WorldChunk additionalChunk`
- `long additionalChunkIndex`
- `Vector3i additionalLocation`
- `BlockType block`
- `ObjectIntPair<String> blockData`
- `int blockId`
- `long chunkIndex`
- `ConnectedBlockResult connectedBlockResult`
- `Vector3i coordinate`  
  _final_
- `Vector3i coordinate`
- `int depth`  
  _final_
- `int depth`
- `QueueEntry entry`
- `Vector3i location`
- `WorldChunk newWorldChunk`
- `Object2ObjectOpenHashMap object2ObjectOpenHashMap`
- `ObjectOpenHashSet<Vector3i> objectOpenHashSet`
- `Vector3i offset`
- `Queue<QueueEntry> queue`

#### Methods / Constructors

- **ctor** `add(offset)`
- **method** `Vector3i coordinate()`  
  _public_
- **method** `int depth()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(additionalBlockId)`
- **ctor** `getChunkIfLoaded(chunkIndex)`
- **ctor** `getChunkIfLoaded(additionalChunkIndex)`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **method** `int hashCode()`  
  _final_
- **ctor** `if(additionalBlock != null)`
- **ctor** `if(depth + 1 < 3)`
- **ctor** `indexChunkFromBlock(location.x, location.z)`
- **ctor** `indexChunkFromBlock(additionalLocation.x, additionalLocation.z)`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectOpenHashSet()`
- **ctor** `poll()`
- **ctor** `QueueEntry(Vector3i coordinate, int depth)`
- **method** `String toString()`  
  _final_

### class `ConnectedBlockResult`

```java
final class ConnectedBlockResult
```

#### Fields

- `ObjectIntPair<String>> additionalConnectedBlocks`
- `String blockTypeKey`  
  _final_
- `return false`
- `int rotationIndex`  
  _final_
- `ConnectedBlockResult that`
- `return true`

#### Methods / Constructors

- **method** `void addAdditionalBlock(@Nonnull Vector3i offset, @Nonnull String blockTypeKey, int rotationIndex)`  
  _public_
- **method** `String blockTypeKey()`  
  _public_
- **method** `public ConnectedBlockResult(@Nonnull String blockTypeKey, int rotationIndex)`
- **method** `boolean equals(Object obj)`  
  _public_
- **method** `ObjectIntPair<String>> getAdditionalConnectedBlocks()`
- **method** `int hashCode()`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **method** `int rotationIndex()`  
  _public_
- **method** `String toString()`  
  _public_


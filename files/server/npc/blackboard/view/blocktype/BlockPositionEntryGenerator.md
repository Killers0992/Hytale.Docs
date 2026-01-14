# server/npc/blackboard/view/blocktype/BlockPositionEntryGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/blocktype/BlockPositionEntryGenerator.java`

## Types

### class `BlockPositionEntryGenerator`

```java
public class BlockPositionEntryGenerator
```

#### Fields

- `Int2ObjectOpenHashMap<List<IBlockPositionData>> blockData`
- `Int2ObjectOpenHashMap<List<IBlockPositionData>> blockData`  
  _private_
- `Int2IntMap blockSetCounts`  
  _final_
- `BlockSetModule blockSetModule`
- `ChunkSectionReference chunkSectionPointer`
- `int count`
- `BlockPositionData data`
- `List<IBlockPositionData> entry`
- `FoundBlockConsumer foundBlockConsumer`  
  _final_
- `int i`
- `IntSet internalIdHolder`  
  _final_
- `int j`
- `int maxBlockType`  
  _private_
- `ObjectArrayList<BlockPositionData> objectArrayList`
- `BitSet searchedBlockSets`  
  _private_
- `BlockSection section`
- `ChunkSectionReference sectionPointer`  
  _private_
- `int type`

#### Methods / Constructors

- **method** `void accept(int blockIndex)`  
  _public_
- **ctor** `add(data)`
- **method** `new BlockPositionData(blockIndex, this.sectionPointer, type)`
- **method** `new BlockPositionData(blockIndex, this.sectionPointer, type)`
- **method** `new BlockPositionProvider(searchedBlockSets, null, changeCounter)`
- **method** `new BlockPositionProvider(searchedBlockSets, null, changeCounter)`
- **method** `new BlockPositionProvider(searchedBlockSets, blockData, changeCounter)`
- **method** `new ChunkSectionReference(chunk, section, sectionIndex)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `for(i = this.searchedBlockSets.nextSetBit(0)`
- **method** `new FoundBlockConsumer()`
- **method** `BlockPositionProvider generate(short changeCounter, int sectionIndex, @Nonnull BlockChunk chunk, IntList unifiedBlocksOfInterest, @Nonnull BitSet searchedBlockSets)`  
  _public_
- **ctor** `get(blockIndex)`
- **ctor** `getBlockData()`
- **method** `Int2ObjectOpenHashMap<List<IBlockPositionData>> getBlockData()`  
  _public_
- **ctor** `getInstance()`
- **ctor** `getMaxBlackboardBlockCountPerType()`
- **ctor** `getOrDefault(i, null)`
- **ctor** `getOrDefault(i, 0)`
- **ctor** `getSectionAtIndex(sectionIndex)`
- **ctor** `if(entry == null)`
- **ctor** `if(count < this.maxBlockType)`
- **ctor** `if(j < this.maxBlockType)`
- **ctor** `if(i == Integer.MAX_VALUE)`
- **ctor** `init(chunkSectionPointer, searchedBlockSets)`
- **method** `void init(ChunkSectionReference sectionPointer, BitSet searchedBlockSets)`  
  _public_
- **method** `new Int2IntOpenHashMap()`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new IntOpenHashSet()`
- **method** `new ObjectArrayList()`
- **ctor** `put(i, objectArrayList)`
- **ctor** `put(i, count + 1)`
- **ctor** `randomRange(count + 1)`
- **ctor** `release()`
- **method** `void release()`  
  _public_
- **ctor** `set(j, data)`
- **ctor** `trim()`

### class `FoundBlockConsumer`

```java
static class FoundBlockConsumer implements IntConsumer
```

#### Fields

- `Int2ObjectOpenHashMap<List<IBlockPositionData>> blockData`  
  _private_
- `Int2IntMap blockSetCounts`  
  _final_
- `BlockSetModule blockSetModule`
- `int count`
- `BlockPositionData data`
- `List<IBlockPositionData> entry`
- `int i`
- `int j`
- `int maxBlockType`  
  _private_
- `ObjectArrayList<BlockPositionData> objectArrayList`
- `BitSet searchedBlockSets`  
  _private_
- `ChunkSectionReference sectionPointer`  
  _private_
- `int type`

#### Methods / Constructors

- **method** `void accept(int blockIndex)`  
  _public_
- **ctor** `add(data)`
- **method** `new BlockPositionData(blockIndex, this.sectionPointer, type)`
- **method** `new BlockPositionData(blockIndex, this.sectionPointer, type)`
- **ctor** `clear()`
- **ctor** `for(i = this.searchedBlockSets.nextSetBit(0)`
- **ctor** `get(blockIndex)`
- **method** `Int2ObjectOpenHashMap<List<IBlockPositionData>> getBlockData()`  
  _public_
- **ctor** `getInstance()`
- **ctor** `getMaxBlackboardBlockCountPerType()`
- **ctor** `getOrDefault(i, null)`
- **ctor** `getOrDefault(i, 0)`
- **ctor** `if(entry == null)`
- **ctor** `if(count < this.maxBlockType)`
- **ctor** `if(j < this.maxBlockType)`
- **ctor** `if(i == Integer.MAX_VALUE)`
- **method** `void init(ChunkSectionReference sectionPointer, BitSet searchedBlockSets)`  
  _public_
- **method** `new Int2IntOpenHashMap()`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **ctor** `put(i, objectArrayList)`
- **ctor** `put(i, count + 1)`
- **ctor** `randomRange(count + 1)`
- **method** `void release()`  
  _public_
- **ctor** `set(j, data)`
- **ctor** `trim()`


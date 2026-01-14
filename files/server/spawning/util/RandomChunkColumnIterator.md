# server/spawning/util/RandomChunkColumnIterator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/util/RandomChunkColumnIterator.java`

## Types

### class `RandomChunkColumnIterator`

```java
public class RandomChunkColumnIterator
```

#### Fields

- `ChunkColumnMask availablePositions`  
  _final_
- `int currentIndex`  
  _private_
- `int index`
- `int index`
- `ChunkColumnMask initialPositions`  
  _final_
- `int lastSavedIteratorPosition`  
  _private_
- `Random random`  
  _final_
- `int range`
- `long seed`  
  _final_
- `int start`

#### Methods / Constructors

- **ctor** `cardinality()`
- **method** `new ChunkColumnMask()`
- **method** `new ChunkColumnMask()`
- **method** `new ChunkColumnMask()`
- **ctor** `clear(index)`
- **ctor** `copyFrom(this.initialPositions)`
- **method** `int getCurrentIndex()`  
  _public_
- **method** `int getCurrentX()`  
  _public_
- **method** `int getCurrentZ()`  
  _public_
- **method** `ChunkColumnMask getInitialPositions()`  
  _public_
- **ctor** `if(index == -1)`
- **ctor** `if(range > 3)`
- **method** `else if(range > 1)`
- **ctor** `if(this.initialPositions == null)`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException()`
- **method** `boolean isAtSavedIteratorPosition()`  
  _public_
- **method** `void markPositionVisited(int index)`  
  _public_
- **method** `void markPositionVisited()`  
  _public_
- **ctor** `markPositionVisited(this.currentIndex)`
- **ctor** `markPositionVisited(index)`
- **ctor** `nextInt(1024)`
- **ctor** `nextInt(1024)`
- **ctor** `nextInt(range - 2)`
- **ctor** `nextInt(range)`
- **ctor** `nextLong()`
- **ctor** `nextLong()`
- **method** `int nextPosition()`  
  _public_
- **method** `return nextPosition(index)`
- **method** `return nextPosition(start)`
- **method** `int nextPosition(int index)`  
  _private_
- **method** `int nextPositionAvoidBorders()`  
  _public_
- **ctor** `nextSetBit(start)`
- **ctor** `nextSetBit(index)`
- **ctor** `positionsLeft()`
- **method** `int positionsLeft()`  
  _public_
- **ctor** `previousSetBit(start)`
- **ctor** `previousSetBit(index)`
- **method** `new Random()`
- **method** `new Random()`
- **method** `new Random()`
- **method** `public RandomChunkColumnIterator()`
- **method** `public RandomChunkColumnIterator(@Nonnull ChunkColumnMask initialPositions)`
- **method** `public RandomChunkColumnIterator(ChunkColumnMask initialPositions, @Nonnull WorldChunk chunk)`
- **ctor** `reset()`
- **ctor** `reset()`
- **method** `void reset()`  
  _private_
- **method** `void saveIteratorPosition()`  
  _public_
- **ctor** `set()`
- **ctor** `setSeed(this.seed)`
- **ctor** `xFromColumn(this.currentIndex)`
- **ctor** `zFromColumn(this.currentIndex)`


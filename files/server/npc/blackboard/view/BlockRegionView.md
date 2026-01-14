# server/npc/blackboard/view/BlockRegionView.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/BlockRegionView.java`

## Types

### class `BlockRegionView`

```java
abstract class BlockRegionView extends IBlackboardView<ViewType>> /* */ implements IBlackboardView<ViewType> /* */ implements IBlackboardView<ViewType> /* */
```

#### Fields

- `int BITS`  
  _final_
- `int BITS2`  
  _final_
- `int blackboardX`
- `int blackboardZ`
- `int SIZE`  
  _final_
- `int SIZE_MASK`  
  _final_

#### Methods / Constructors

- **method** `int chunkToRegionalBlackboardCoordinate(int pos)`  
  _static_
- **method** `int indexBlock(int x, int y, int z)`  
  _static_
- **ctor** `indexChunk(x, z)`
- **method** `int indexSection(int y)`  
  _static_
- **method** `long indexView(int x, int z)`  
  _static_
- **method** `return indexView(blackboardX, blackboardZ)`
- **method** `long indexViewFromChunkCoordinates(int x, int z)`  
  _static_
- **method** `long indexViewFromWorldPosition(@Nonnull Vector3d pos)`  
  _static_
- **method** `int toRegionalBlackboardCoordinate(int pos)`  
  _static_
- **method** `int toWorldCoordinate(int pos)`  
  _static_
- **method** `int xFromIndex(int index)`  
  _static_
- **ctor** `xOfChunkIndex(index)`
- **method** `int xOfViewIndex(long index)`  
  _static_
- **method** `int yFromIndex(int index)`  
  _static_
- **method** `int zFromIndex(int index)`  
  _static_
- **ctor** `zOfChunkIndex(index)`
- **method** `int zOfViewIndex(long index)`  
  _static_


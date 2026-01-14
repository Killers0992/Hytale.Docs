# server/npc/navigation/AStarDebugBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/navigation/AStarDebugBase.java`

## Types

### class `AStarDebugBase`

```java
public class AStarDebugBase
```

#### Fields

- `AStarBase aStarBase`  
  _protected_
- `char BLOCKED_NODE`  
  _final_
- `String BORDER_PATTERN`  
  _final_
- `char CENTER`  
  _final_
- `String CENTER_PATTERN`  
  _final_
- `char CLOSED_NODE`  
  _final_
- `char CLOSED_PATH_NODE`  
  _final_
- `int column`
- `int columns`
- `char CROSS`  
  _final_
- `return def`
- `return def`
- `int e`
- `char END_POSITION`  
  _final_
- `boolean evenStart`
- `ObjectIterator<Long2ObjectMap.Entry<AStarNode>> fastIterator`
- `boolean finalPath`
- `String first`
- `char HLINE`  
  _final_
- `int i`
- `int i`
- `int index`
- `Path iter`
- `int length`
- `HytaleLogger logger`  
  _protected_
- `HytaleLogger.Api loggerInfo`  
  _protected_
- `StringBuilder[] map`
- `int maxLength`
- `AStarNode node`
- `AStarNode node`
- `AStarNode node`
- `int offset`
- `char OPEN_NODE`  
  _final_
- `char OPEN_PATH_NODE`  
  _final_
- `int openCount`
- `< openCount`
- `< openCount`
- `int openCount`
- `int openCount`
- `List<AStarNode> openNodes`
- `List<AStarNode> openNodes`
- `List<AStarNode> openNodes`
- `s opens`
- `AStarNode path`
- `int pos`
- `int row`
- `int rows`
- `< rows`
- `int s`
- `String second`
- `AStarNode start`
- `char START_POSITION`  
  _final_
- `long startPositionIndex`
- `s total`
- `Long2ObjectMap<AStarNode> visitedBlocks`
- `char VLINE`  
  _final_
- `int x`
- `int z`

#### Methods / Constructors

- **method** `public AStarDebugBase(AStarBase base, @Nonnull HytaleLogger logger)`
- **ctor** `at(Level.INFO)`
- **ctor** `drawMapFinish(map, minX, minZ)`
- **method** `void drawMapFinish(StringBuilder[] map, int minX, int minZ)`  
  _protected_
- **method** `void dumpMap(boolean drawPath, MotionController controller)`  
  _public_
- **ctor** `dumpMap(start, finalPath, controller)`
- **method** `void dumpMap(@Nullable AStarNode pathNode, boolean isFinalPath, MotionController controller)`  
  _public_
- **method** `void dumpOpens(MotionController controller)`  
  _public_
- **method** `void dumpPath()`  
  _public_
- **ctor** `fastIterator(visitedBlocks)`
- **ctor** `fastIterator(visitedBlocks)`
- **ctor** `for(i = 0; i < openCount; i++)`
- **ctor** `for(i = 0; i < openCount; i++)`
- **ctor** `for(int i = 0; i < rows; i += 2)`
- **ctor** `for(StringBuilder stringBuilder : map)`
- **ctor** `get(openCount - 1)`
- **ctor** `getDumpMapRegionX(s)`
- **method** `int getDumpMapRegionX(int def)`  
  _protected_
- **ctor** `getDumpMapRegionZ(s)`
- **method** `int getDumpMapRegionZ(int def)`  
  _protected_
- **method** `String getExtraLogString(MotionController controller)`  
  _protected_
- **ctor** `getLength()`
- **ctor** `getLength()`
- **ctor** `getNextPathNode()`
- **ctor** `getOpenCount()`
- **ctor** `getOpenCount()`
- **ctor** `getOpenCount()`
- **ctor** `getOpenNodes()`
- **ctor** `getOpenNodes()`
- **ctor** `getOpenNodes()`
- **ctor** `getPath()`
- **ctor** `getPath()`
- **ctor** `getPredecessor()`
- **ctor** `getStartPositionIndex()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getVisitedBlocks()`
- **ctor** `if(drawPath)`
- **ctor** `if(path != null)`
- **method** `else if(openCount > 0)`
- **ctor** `if(s < e)`
- **ctor** `if(s < e)`
- **ctor** `if(pathNode != null)`
- **ctor** `plot(startPositionIndex, '@', map, minX, minZ)`
- **method** `void plot(long positionIndex, char character, @Nonnull StringBuilder[] map, int minX, int minZ)`  
  _protected_
- **ctor** `repeat(1025)`
- **ctor** `repeat(1025)`
- **ctor** `setCharAt(column, character)`
- **method** `new StringBuilder(first)`
- **method** `new StringBuilder(second)`
- **ctor** `while(node != null)`
- **ctor** `while(pathNode != null)`
- **ctor** `while(--index >= 0)`
- **ctor** `xFromIndex(startPositionIndex)`
- **ctor** `zFromIndex(startPositionIndex)`


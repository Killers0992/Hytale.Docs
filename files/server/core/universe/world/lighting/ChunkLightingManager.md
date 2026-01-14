# server/core/universe/world/lighting/ChunkLightingManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/lighting/ChunkLightingManager.java`

## Types

### class `ChunkLightingManager`

```java
public class ChunkLightingManager implements Runnable
```

#### Fields

- `WorldChunk chunk`
- `Vector3i chunkPos`
- `int chunkY`
- `int count`
- `int currentSize`
- `return false`
- `return false`
- `int i`
- `int lastSize`
- `LightCalculation lightCalculation`  
  _private_
- `HytaleLogger logger`  
  _final_
- `Vector3i pos`
- `ObjectArrayFIFOQueue<Vector3i> queue`  
  _final_
- `StringBuilder sb`
- `BlockSection section`
- `Semaphore semaphore`  
  _final_
- `Set<Vector3i> set`  
  _final_
- `Thread thread`  
  _final_
- `return true`
- `return true`
- `World world`  
  _final_
- `int x`
- `int y`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `acquire()`
- **method** `void addToQueue(Vector3i chunkPosition)`  
  _public_
- **ctor** `append('\n')`
- **ctor** `catch(InterruptedException ignored)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(InterruptedException ignored)`
- **method** `public ChunkLightingManager(@Nonnull World world)`
- **ctor** `contains(chunkPosition)`
- **ctor** `dequeue()`
- **ctor** `drainPermits()`
- **ctor** `enqueue(chunkPosition)`
- **ctor** `enqueue(chunkPosition)`
- **method** `new FloodLightCalculation(this)`
- **ctor** `for(int chunkY = 0; chunkY < 10; chunkY++)`
- **ctor** `for(int y = 0; y < 10; y++)`
- **ctor** `forEach(index -> { /* */ int x = ChunkUtil.xOfChunkIndex(index)`
- **method** `LightCalculation getLightCalculation()`  
  _public_
- **method** `HytaleLogger getLogger()`  
  _protected_
- **method** `int getQueueSize()`  
  _public_
- **ctor** `getSectionAtIndex(y)`
- **method** `World getWorld()`  
  _public_
- **ctor** `if(currentSize != lastSize)`
- **ctor** `if(count <= currentSize)`
- **ctor** `if(i > 5000)`
- **ctor** `if(BlockChunk.SEND_LOCAL_LIGHTING_DATA || BlockChunk.SEND_GLOBAL_LIGHTING_DATA)`
- **method** `void init(WorldChunk worldChunk)`  
  _public_
- **ctor** `init(worldChunk)`
- **ctor** `interrupt()`
- **method** `boolean interrupt()`  
  _public_
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `invalidateChunkSection(y)`
- **method** `boolean invalidateLightAtBlock(WorldChunk worldChunk, int blockX, int blockY, int blockZ, BlockType blockType, int oldHeight, int newHeight)`  
  _public_
- **ctor** `invalidateLightAtBlock(worldChunk, blockX, blockY, blockZ, blockType, oldHeight, newHeight)`
- **method** `boolean invalidateLightInChunk(WorldChunk worldChunk)`  
  _public_
- **method** `boolean invalidateLightInChunkSection(WorldChunk worldChunk, int sectionIndex)`  
  _public_
- **ctor** `invalidateLightInChunkSections(worldChunk, 0, 10)`
- **ctor** `invalidateLightInChunkSections(worldChunk, sectionIndex, sectionIndex + 1)`
- **method** `boolean invalidateLightInChunkSections(WorldChunk worldChunk, int sectionIndexFrom, int sectionIndexTo)`  
  _public_
- **ctor** `invalidateLightInChunkSections(worldChunk, sectionIndexFrom, sectionIndexTo)`
- **method** `void invalidateLoadedChunks()`  
  _public_
- **ctor** `invalidateLocalLight()`
- **method** `boolean isQueued(int chunkX, int chunkZ)`  
  _public_
- **method** `boolean isQueued(Vector3i chunkPosition)`  
  _public_
- **ctor** `log("Failed to calculate lighting for: %s", chunkPosition)`
- **ctor** `newKeySet()`
- **method** `new ObjectArrayFIFOQueue()`
- **ctor** `process(pos)`
- **method** `void process(Vector3i chunkPosition)`  
  _private_
- **ctor** `release(1)`
- **ctor** `remove(chunkPosition)`
- **ctor** `remove(chunkPosition)`
- **method** `void run()`  
  _public_
- **method** `new Semaphore(1)`
- **ctor** `setDaemon(true)`
- **method** `void setLightCalculation(LightCalculation lightCalculation)`  
  _public_
- **ctor** `setY(chunkY)`
- **ctor** `size()`
- **ctor** `size()`
- **method** `void start()`  
  _public_
- **ctor** `start()`
- **method** `void stop()`  
  _public_
- **ctor** `stop()`
- **method** `new StringBuilder()`
- **ctor** `synchronized(this.queue)`
- **ctor** `synchronized(this.queue)`
- **ctor** `synchronized(this.queue)`
- **ctor** `synchronized(this.queue)`
- **ctor** `synchronized(this.queue)`
- **method** `new Vector3i(chunkX, 0, chunkZ)`
- **ctor** `yield()`
- **ctor** `zOfChunkIndex(index)`


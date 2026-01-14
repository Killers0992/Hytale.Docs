# server/worldgen/util/ChunkWorkerThreadFactory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/ChunkWorkerThreadFactory.java`

## Types

### class `ChunkWorkerThreadFactory`

```java
public class ChunkWorkerThreadFactory implements ThreadFactory /* */
```

#### Fields

- `ChunkGenerator chunkGenerator`  
  _final_
- `ChunkGenerator chunkGenerator`  
  _final_
- `AtomicInteger FACTORY_COUNTER`  
  _final_
- `Integer factoryId`  
  _final_
- `ChunkGeneratorResource resource`
- `AtomicInteger threadCounter`  
  _final_
- `Integer threadId`
- `String threadName`
- `String threadNameFormat`  
  _final_
- `ChunkWorker workerThread`
- `return workerThread`

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **method** `new AtomicInteger()`
- **method** `new ChunkWorker(r, threadName, this.chunkGenerator)`
- **method** `protected ChunkWorker(Runnable r, @Nonnull String name, ChunkGenerator chunkGenerator)`
- **method** `public ChunkWorkerThreadFactory(ChunkGenerator chunkGenerator, String threadNameFormat)`
- **ctor** `format(this.threadNameFormat, new Object[] { this.factoryId, threadId })`
- **ctor** `getResource()`
- **ctor** `init(this.chunkGenerator)`
- **method** `Thread newThread(Runnable r)`  
  _public_
- **ctor** `release()`
- **method** `void run()`  
  _public_
- **ctor** `run()`
- **ctor** `setDaemon(true)`
- **ctor** `super(r, name)`
- **method** `String toString()`  
  _public_

### class `ChunkWorker`

```java
static class ChunkWorker extends Thread /* */
```

#### Fields

- `ChunkGenerator chunkGenerator`  
  _final_
- `ChunkGeneratorResource resource`

#### Methods / Constructors

- **method** `protected ChunkWorker(Runnable r, @Nonnull String name, ChunkGenerator chunkGenerator)`
- **ctor** `getResource()`
- **ctor** `init(this.chunkGenerator)`
- **ctor** `release()`
- **method** `void run()`  
  _public_
- **ctor** `run()`
- **ctor** `super(r, name)`


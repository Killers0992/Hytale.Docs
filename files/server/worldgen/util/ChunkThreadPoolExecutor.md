# server/worldgen/util/ChunkThreadPoolExecutor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/ChunkThreadPoolExecutor.java`

## Types

### class `ChunkThreadPoolExecutor`

```java
final class ChunkThreadPoolExecutor extends ThreadPoolExecutor
```

#### Fields

- `int generation`  
  _final_
- `AtomicInteger GENERATION_COUNTER`  
  _final_
- `Runnable shutdownHook`  
  _final_

#### Methods / Constructors

- **method** `new AtomicInteger(0)`
- **method** `public ChunkThreadPoolExecutor(int corePoolSize, int maximumPoolSize, long keepAliveTime, TimeUnit unit, BlockingQueue<Runnable> workQueue, ThreadFactory threadFactory, Runnable shutdownHook)`
- **ctor** `getAndIncrement()`
- **ctor** `log("Initialized ChunkGenerator-%d executor", this.generation)`
- **ctor** `log("ChunkGenerator-%d executor shutdown complete", this.generation)`
- **ctor** `run()`
- **ctor** `super(corePoolSize, maximumPoolSize, keepAliveTime, unit, workQueue, threadFactory)`
- **method** `void terminated()`  
  _protected_


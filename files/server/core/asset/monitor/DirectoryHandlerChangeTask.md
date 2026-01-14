# server/core/asset/monitor/DirectoryHandlerChangeTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/monitor/DirectoryHandlerChangeTask.java`

## Types

### class `DirectoryHandlerChangeTask`

```java
public class DirectoryHandlerChangeTask implements Runnable /* */
```

#### Fields

- `long ACCUMULATION_DELAY_MILLIS`  
  _final_
- `AssetMonitor assetMonitor`  
  _final_
- `AtomicBoolean changed`  
  _final_
- `PathEvent>> entries`
- `PathEvent> entry`
- `Set<String> fileNames`
- `AssetMonitorHandler handler`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `EventKind> object2ObjectOpenHashMap`
- `PathEvent>> objectListIterator`
- `Path parent`  
  _final_
- `PathEvent> paths`
- `ScheduledFuture<?> task`  
  _final_

#### Methods / Constructors

- **method** `void addPath(Path path, PathEvent pathEvent)`  
  _public_
- **method** `new AtomicBoolean(true)`
- **ctor** `cancel(false)`
- **ctor** `cancelSchedule()`
- **ctor** `cancelSchedule()`
- **method** `void cancelSchedule()`  
  _public_
- **ctor** `catch(Exception e)`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `public DirectoryHandlerChangeTask(AssetMonitor assetMonitor, Path parent, AssetMonitorHandler handler)`
- **ctor** `for(ObjectListIterator<Map.Entry<Path, PathEvent>> objectListIterator = entries.iterator()`
- **ctor** `forEnclosingClass()`
- **method** `AssetMonitor getAssetMonitor()`  
  _public_
- **method** `AssetMonitorHandler getHandler()`  
  _public_
- **method** `Path getParent()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `log("run: %s", this.paths)`
- **ctor** `log("Failed to run: %s", this)`
- **method** `void markChanged()`  
  _public_
- **ctor** `next()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `put(path, pathEvent)`
- **ctor** `remove(path)`
- **ctor** `removeHookChangeTask(this)`
- **method** `void removePath(Path path)`  
  _public_
- **method** `void run()`  
  _public_
- **ctor** `runTask(this, 1000L)`
- **ctor** `set(true)`
- **ctor** `set(true)`
- **ctor** `set(true)`
- **method** `String toString()`  
  _public_


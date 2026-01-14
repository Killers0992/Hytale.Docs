# server/core/asset/monitor/AssetMonitor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/monitor/AssetMonitor.java`

## Types

### class `AssetMonitor`

```java
public class AssetMonitor
```

#### Fields

- `boolean createdOrModified`
- `DirectoryHandlerChangeTask>> directoryHandlerChangeTasks`
- `List<AssetMonitorHandler>> directoryMonitors`
- `ScheduledExecutorService EXECUTOR`  
  _final_
- `FileChangeTask> fileChangeTasks`
- `AssetMonitorHandler hook`
- `HytaleLogger LOGGER`  
  _final_
- `Path normalize`
- `Path normalize`
- `return null`
- `FileChangeTask oldTask`
- `Path parent`
- `Path parent`
- `Path path`
- `PathWatcherThread pathWatcherThread`  
  _final_
- `DirectoryHandlerChangeTask> tasks`

#### Methods / Constructors

- **ctor** `add(handler)`
- **ctor** `addPath(path, pathEvent)`
- **method** `public AssetMonitor()`
- **ctor** `cancelSchedule()`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(NoSuchFileException|java.io.FileNotFoundException|java.nio.file.AccessDeniedException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(Exception e)`
- **ctor** `computeIfAbsent(normalize, SneakyThrow.sneakyFunction(k -> { /* */ this.pathWatcherThread.addPath(k)`
- **ctor** `computeIfAbsent(normalize, SneakyThrow.sneakyFunction(k -> { /* */ this.pathWatcherThread.addPath(k)`
- **ctor** `forEnclosingClass()`
- **ctor** `getHandler()`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **ctor** `log("Monitoring Directory: %s", normalize)`
- **ctor** `log("Failed to monitor directory: %s", path)`
- **ctor** `log("Monitoring Directory: %s", normalize)`
- **ctor** `log("Failed to monitor directory: %s", path)`
- **ctor** `log("onChange: %s of %s", file, eventKind)`
- **ctor** `log("The asset file '%s' was deleted before we could load/update it!", path)`
- **ctor** `log("The asset file '%s' was deleted before we could load/update it!", path)`
- **ctor** `log("Failed to queue asset to be reloaded %s", path)`
- **ctor** `log("onDelayedChange: %s of %s", path, pathEvent)`
- **ctor** `log("Failed to run directoryHandler.test for parent: %s, %s of %s", parent, path, pathEvent)`
- **method** `void markChanged(@Nonnull Path path)`  
  _public_
- **ctor** `markChanged()`
- **method** `void monitorDirectoryFiles(@Nonnull Path path, @Nonnull AssetMonitorHandler handler)`  
  _public_
- **ctor** `normalize()`
- **ctor** `normalize()`
- **ctor** `normalize()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `void onChange(@Nonnull Path file, EventKind eventKind)`  
  _protected_
- **method** `void onDelayedChange(@Nonnull Path path, @Nonnull PathEvent pathEvent)`  
  _public_
- **method** `new PathWatcherThread(this::onChange)`
- **ctor** `remove(path)`
- **ctor** `remove(hook)`
- **method** `void removeFileChangeTask(@Nonnull FileChangeTask fileChangeTask)`  
  _public_
- **method** `void removeHookChangeTask(@Nonnull DirectoryHandlerChangeTask directoryHandlerChangeTask)`  
  _public_
- **method** `void removeMonitorDirectoryFiles(@Nonnull Path path, @Nonnull Object key)`  
  _public_
- **ctor** `removePath(path)`
- **method** `ScheduledFuture<?> runTask(@Nonnull Runnable task, long millisDelay)`  
  _static_
- **ctor** `scheduleWithFixedDelay(task, millisDelay, millisDelay, TimeUnit.MILLISECONDS)`
- **method** `void shutdown()`  
  _public_
- **ctor** `shutdown()`
- **ctor** `start()`


# server/core/asset/monitor/PathWatcherThread.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/monitor/PathWatcherThread.java`

## Types

### class `PathWatcherThread`

```java
public class PathWatcherThread implements Runnable
```

#### Fields

- `EventKind> consumer`
- `Path directory`
- `boolean HAS_FILE_TREE_SUPPORT`  
  _final_
- `WatchKey key`
- `WatchKey keys`
- `WatchEvent.Kind<?> kind`
- `HytaleLogger LOGGER`  
  _final_
- `WatchEvent.Modifier[] modifiers`
- `Path parent`
- `Path path`
- `WatchEvent<Path> pathEvent`
- `WatchKey> registered`
- `WatchService service`  
  _final_
- `Stream<Path> stream`
- `Thread thread`  
  _final_
- `throw throwable`
- `WatchEvent.Kind<?>[] WATCH_EVENT_KINDS`  
  _final_

#### Methods / Constructors

- **ctor** `addPath(path)`
- **method** `void addPath(Path path)`  
  _public_
- **ctor** `addSuppressed(throwable1)`
- **ctor** `catch(InterruptedException ignored)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(IOException iOException)`
- **ctor** `catch(IOException iOException)`
- **ctor** `catch(InterruptedException ignored)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `forEnclosingClass()`
- **ctor** `get(parent)`
- **ctor** `getParent()`
- **ctor** `if(kind == StandardWatchEventKinds.OVERFLOW)`
- **ctor** `if(keys != null)`
- **ctor** `if(HAS_FILE_TREE_SUPPORT)`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `join(1000L)`
- **ctor** `kind()`
- **ctor** `log("Exception occurred when polling:")`
- **ctor** `log("Stopped polling for changes in assets. Server will need to be rebooted to load changes!")`
- **ctor** `log("Register path: %s", path)`
- **ctor** `log("Register path: %s", childPath)`
- **ctor** `log("Watching path: %s", path)`
- **ctor** `newWatchService()`
- **method** `public PathWatcherThread(BiConsumer<Path, EventKind> consumer)`
- **method** `void run()`  
  _final_
- **ctor** `setDaemon(true)`
- **method** `void shutdown()`  
  _public_
- **method** `void start()`  
  _public_
- **ctor** `start()`
- **ctor** `take()`
- **method** `new Thread(this, "PathWatcher")`
- **ctor** `toAbsolutePath()`
- **ctor** `walk(path, FileUtil.DEFAULT_WALK_TREE_OPTIONS_ARRAY)`
- **ctor** `watchable()`
- **ctor** `watchPath(path)`
- **ctor** `watchPath(path)`
- **method** `void watchPath(@Nonnull Path path)`  
  _private_


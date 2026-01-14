# server/core/asset/monitor/FileChangeTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/monitor/FileChangeTask.java`

## Types

### class `FileChangeTask`

```java
public class FileChangeTask implements Runnable /* */
```

#### Fields

- `AssetMonitor assetMonitor`  
  _final_
- `boolean createdOrModified`  
  _final_
- `long FILE_SIZE_CHECK_DELAY_MILLIS`  
  _final_
- `BasicFileAttributes fileAttributes`
- `BasicFileAttributes fileAttributes`
- `long lastSize`  
  _private_
- `HytaleLogger LOGGER`  
  _final_
- `Path path`  
  _final_
- `PathEvent pathEvent`  
  _final_
- `long size`
- `long size`
- `ScheduledFuture<?> task`  
  _final_

#### Methods / Constructors

- **ctor** `cancel(false)`
- **ctor** `cancelSchedule()`
- **ctor** `cancelSchedule()`
- **method** `void cancelSchedule()`  
  _public_
- **ctor** `catch(NoSuchFileException|java.io.FileNotFoundException e)`
- **ctor** `catch(Throwable e)`
- **method** `public FileChangeTask(AssetMonitor assetMonitor, @Nonnull Path path, @Nonnull PathEvent pathEvent)`
- **ctor** `forEnclosingClass()`
- **method** `AssetMonitor getAssetMonitor()`  
  _public_
- **method** `Path getPath()`  
  _public_
- **method** `PathEvent getPathEvent()`  
  _public_
- **ctor** `if(this.createdOrModified)`
- **ctor** `if(this.createdOrModified)`
- **ctor** `if(size > this.lastSize)`
- **ctor** `log("The asset file '%s' was deleted before we could load/update it!", this.path)`
- **ctor** `log("The asset file '%s' was deleted before we could load/update it!", this.path)`
- **ctor** `log("Failed to handle file change %s", this.path)`
- **ctor** `markChanged(this.path)`
- **ctor** `onDelayedChange(this.path, this.pathEvent)`
- **ctor** `readAttributes(path, BasicFileAttributes.class, new java.nio.file.LinkOption[0])`
- **ctor** `readAttributes(this.path, BasicFileAttributes.class, new java.nio.file.LinkOption[0])`
- **ctor** `removeFileChangeTask(this)`
- **method** `void run()`  
  _public_
- **ctor** `runTask(this, 200L)`
- **ctor** `size()`
- **ctor** `size()`
- **method** `String toString()`  
  _public_


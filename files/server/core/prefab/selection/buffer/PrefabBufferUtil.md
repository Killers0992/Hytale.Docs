# server/core/prefab/selection/buffer/PrefabBufferUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/prefab/selection/buffer/PrefabBufferUtil.java`

## Types

### class `PrefabBufferUtil`

```java
public class PrefabBufferUtil
```

#### Fields

- `ByteBuf buf`
- `PrefabBuffer buffer`
- `return buffer`
- `PrefabBuffer buffer`  
  _private_
- `WeakReference<CachedEntry>> CACHE`
- `Path CACHE_PATH`  
  _final_
- `CachedEntry cached`
- `BasicFileAttributes cachedAttr`
- `Path cachedLpfPath`
- `CachedEntry cachedPrefab`
- `SeekableByteChannel channel`
- `SeekableByteChannel channel`
- `Pattern FILE_SUFFIX_PATTERN`  
  _final_
- `String FILE_SUFFIX_REGEX`  
  _final_
- `String fileName`
- `String fileNameStr`
- `String JSON_FILE_SUFFIX`  
  _final_
- `String JSON_LPF_FILE_SUFFIX`  
  _final_
- `Path jsonPath`
- `long l`
- `StampedLock lock`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `String LPF_FILE_SUFFIX`  
  _final_
- `Path lpfConvertedPath`
- `Path lpfPath`
- `return null`
- `AssetPack pack`
- `PrefabBuffer prefabBuffer`
- `return prefabBuffer`
- `return ref`
- `WeakReference<CachedEntry> reference`
- `String safePackName`
- `int size`
- `long stamp`
- `FileTime targetModifiedTime`
- `CachedEntry[] temp`

#### Methods / Constructors

- **ctor** `addSuppressed(x2)`
- **ctor** `addSuppressed(x2)`
- **ctor** `buffer(size)`
- **ctor** `catch(IOException iOException)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(Throwable t$)`
- **ctor** `catch(Throwable t$)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException iOException)`
- **ctor** `catch(CompletionException e)`
- **ctor** `catch(IOException iOException)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(Exception e)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `deleteIfExists(cachedLpfPath)`
- **ctor** `deserialize(path, buf)`
- **ctor** `findAssetPackForPath(path)`
- **ctor** `forEnclosingClass()`
- **ctor** `get(path)`
- **ctor** `get()`
- **method** `IPrefabBuffer getCached(@Nonnull Path path)`  
  _static_
- **ctor** `getOrCreateCacheEntry(path)`
- **method** `CachedEntry getOrCreateCacheEntry(Path path)`  
  _static_
- **ctor** `if(cachedPrefab != null)`
- **ctor** `if(cachedPrefab.buffer != null)`
- **ctor** `if(cachedPrefab.buffer != null)`
- **ctor** `if(pack != null)`
- **ctor** `if(ref != null)`
- **ctor** `if(cached != null)`
- **method** `new IOException("Didn't read full file!")`
- **ctor** `join()`
- **ctor** `lastModifiedTime()`
- **ctor** `lastModifiedTime()`
- **ctor** `loadBuffer(path)`
- **method** `PrefabBuffer loadBuffer(@Nonnull Path path)`  
  _static_
- **method** `return loadFromJson(pack, path, cachedLpfPath, jsonPath)`
- **method** `PrefabBuffer loadFromJson(@Nullable AssetPack pack, Path path, @Nonnull Path cachedLpfPath, @Nonnull Path jsonPath)`  
  _static_
- **method** `return loadFromLPF(path, lpfPath)`
- **method** `return loadFromLPF(path, lpfConvertedPath)`
- **method** `PrefabBuffer loadFromLPF(@Nonnull Path path, @Nonnull Path realPath)`  
  _static_
- **ctor** `log("Failed to load %s", cachedLpfPath)`
- **ctor** `log("Failed to save prefab cache %s", cachedLpfPath)`
- **ctor** `newAccess()`
- **ctor** `newAccess()`
- **ctor** `newAccess()`
- **ctor** `newByteChannel(path, new java.nio.file.OpenOption[0])`
- **ctor** `readAttributes(cachedLpfPath, BasicFileAttributes.class, new java.nio.file.LinkOption[0])`
- **method** `PrefabBuffer readFromFile(@Nonnull Path path)`  
  _static_
- **method** `return readFromFile(realPath)`
- **method** `return readFromFile(cachedLpfPath)`
- **method** `CompletableFuture<PrefabBuffer> readFromFileAsync(@Nonnull Path path)`  
  _static_
- **ctor** `readLock()`
- **ctor** `replace(".prefab.json", "")`
- **ctor** `replaceAll("_")`
- **ctor** `resolveSibling(fileName + ".lpf")`
- **ctor** `resolveSibling(fileName + ".prefab.json.lpf")`
- **ctor** `resolveSibling(fileName + ".prefab.json.lpf")`
- **ctor** `resolveSibling(fileName + ".prefab.json")`
- **ctor** `setLastModifiedTime(cachedLpfPath, targetModifiedTime)`
- **ctor** `size()`
- **ctor** `sneakyThrow(e)`
- **method** `new StampedLock()`
- **ctor** `toString()`
- **ctor** `unlockRead(l)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `writeLock()`
- **ctor** `writerIndex(size)`
- **method** `CompletableFuture<Void> writeToFileAsync(@Nonnull PrefabBuffer prefab, @Nonnull Path path)`  
  _static_

### class `CachedEntry`

```java
static class CachedEntry
```

#### Fields

- `PrefabBuffer buffer`  
  _private_
- `StampedLock lock`  
  _final_

#### Methods / Constructors

- **method** `new StampedLock()`


# assetstore/event/AssetMonitorEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/event/AssetMonitorEvent.java`

## Types

### class `AssetMonitorEvent`

```java
abstract class AssetMonitorEvent implements IEvent<T> /* */
```

#### Fields

- `String assetPack`  
  _final_
- `List<Path> createdOrModifiedDirectories`  
  _final_
- `List<Path> createdOrModifiedFilesToLoad`  
  _final_
- `List<Path> removedFilesAndDirectories`  
  _final_
- `List<Path> removedFilesToUnload`  
  _final_

#### Methods / Constructors

- **method** `public AssetMonitorEvent(@Nonnull String assetPack, @Nonnull List<Path> createdOrModified, @Nonnull List<Path> removed, @Nonnull List<Path> createdDirectories, @Nonnull List<Path> removedDirectories)`
- **method** `String getAssetPack()`  
  _public_
- **method** `List<Path> getCreatedOrModifiedDirectories()`  
  _public_
- **method** `List<Path> getCreatedOrModifiedFilesToLoad()`  
  _public_
- **method** `List<Path> getRemovedFilesAndDirectories()`  
  _public_
- **method** `List<Path> getRemovedFilesToUnload()`  
  _public_


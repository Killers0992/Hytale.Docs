# server/core/asset/common/asset/FileCommonAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/common/asset/FileCommonAsset.java`

## Types

### class `FileCommonAsset`

```java
public class FileCommonAsset extends CommonAsset
```

#### Fields

- `Path file`  
  _final_

#### Methods / Constructors

- **method** `public FileCommonAsset(Path file, @Nonnull String name, byte[] bytes)`
- **method** `public FileCommonAsset(Path file, @Nonnull String name, @Nonnull String hash, byte[] bytes)`
- **method** `CompletableFuture<byte[]> getBlob0()`  
  _public_
- **method** `Path getFile()`  
  _public_
- **ctor** `super(name, bytes)`
- **ctor** `super(name, hash, bytes)`
- **method** `String toString()`  
  _public_


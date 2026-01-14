# server/core/util/io/FileUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/io/FileUtil.java`

## Types

### class `FileUtil`

```java
public class FileUtil
```

#### Fields

- `FileVisitOption[] DEFAULT_WALK_TREE_OPTIONS_ARRAY`  
  _final_
- `Set<FileVisitOption> DEFAULT_WALK_TREE_OPTIONS_SET`  
  _final_
- `Set<OpenOption> DEFAULT_WRITE_OPTIONS`  
  _final_
- `Path destinationSubPath`
- `Path destinationSubPath`
- `Path filePath`
- `Pattern INVALID_FILENAME_CHARACTERS`  
  _final_
- `int len`
- `Stream<Path> paths`
- `Stream<Path> paths`
- `Path relative`
- `Path relative`
- `OutputStream stream`
- `Stream<Path> stream`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `closeEntry()`
- **ctor** `compile("[<>:\"|?*/\\\\]")`
- **ctor** `copy(originSubPath, destinationSubPath, new CopyOption[0])`
- **method** `void copyDirectory(@Nonnull Path origin, @Nonnull Path destination)`  
  _static_
- **method** `void deleteDirectory(@Nonnull Path path)`  
  _static_
- **ctor** `forEach(originSubPath -> { /* */ try { /* */ Path relative = origin.relativize(originSubPath)`
- **ctor** `move(originSubPath, destinationSubPath, options)`
- **method** `void moveDirectoryContents(@Nonnull Path origin, @Nonnull Path destination, CopyOption... options)`  
  _static_
- **ctor** `newOutputStream(filePath, new OpenOption[0])`
- **ctor** `of(StandardOpenOption.CREATE, StandardOpenOption.TRUNCATE_EXISTING, StandardOpenOption.WRITE)`
- **ctor** `of()`
- **ctor** `relativize(originSubPath)`
- **ctor** `resolve(name)`
- **ctor** `resolve(relative)`
- **ctor** `resolve(relative)`
- **method** `new RuntimeException("Error copying path", t)`
- **method** `new RuntimeException("Error moving path", t)`
- **method** `void unzipFile(@Nonnull Path path, @Nonnull byte[] buffer, @Nonnull ZipInputStream zipStream, @Nonnull ZipEntry zipEntry, @Nonnull String name)`  
  _static_
- **ctor** `walk(origin, new FileVisitOption[0])`
- **ctor** `walk(origin, new FileVisitOption[0])`
- **ctor** `walk(path, new FileVisitOption[0])`
- **ctor** `write(buffer, 0, len)`


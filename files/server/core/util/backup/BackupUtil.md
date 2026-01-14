# server/core/util/backup/BackupUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/backup/BackupUtil.java`

## Types

### class `BackupUtil`

```java
class BackupUtil
```

#### Fields

- `byte[] buffer`
- `CRC32 crc`
- `List<Path> files`
- `Stream<Path> files`
- `boolean hasPermission`
- `InputStream inputStream`
- `int len`
- `List<Path> list`
- `return list`
- `Message message`
- `return null`
- `return null`
- `long size`
- `Stream<Path> stream`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `ZipEntry zipEntry`
- `List<Path> zipFiles`
- `ZipOutputStream zipOutputStream`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **method** `void broadcastBackupError(Throwable cause)`  
  _static_
- **method** `void broadcastBackupStatus(boolean isWorldSaving)`  
  _static_
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(IOException e)`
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
- **ctor** `close()`
- **ctor** `closeEntry()`
- **ctor** `copy(path, zipOutputStream)`
- **method** `new CRC32()`
- **ctor** `creationTime()`
- **method** `List<Path> findOldBackups(@Nonnull Path backupDirectory, int maxBackupCount)`  
  _static_
- **ctor** `for(Path path : files)`
- **ctor** `fromMillis(0L)`
- **ctor** `if(hasPermission)`
- **ctor** `list(backupDirectory)`
- **ctor** `newInputStream(path, new java.nio.file.OpenOption[0])`
- **ctor** `putNextEntry(zipEntry)`
- **ctor** `sendMessage(message)`
- **ctor** `setCompressedSize(size)`
- **ctor** `setLevel(0)`
- **ctor** `setMethod(0)`
- **ctor** `setSize(size)`
- **ctor** `size(path)`
- **ctor** `toList()`
- **ctor** `toList()`
- **ctor** `update(buffer, 0, len)`
- **ctor** `walk(sourceDir, new java.nio.file.FileVisitOption[0])`
- **method** `void walkFileTreeAndZip(@Nonnull Path sourceDir, @Nonnull Path zipPath)`  
  _static_


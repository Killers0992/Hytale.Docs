# server/core/universe/datastore/DiskDataStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/datastore/DiskDataStore.java`

## Types

### class `DiskDataStore`

```java
public class DiskDataStore implements DataStore<T>
```

#### Fields

- `BsonDocument bsonValue`
- `BuilderCodec<T> codec`  
  _final_
- `String EXTENSION`  
  _final_
- `String EXTENSION_BACKUP`  
  _final_
- `int EXTENSION_LEN`  
  _final_
- `ExtraInfo extraInfo`
- `String fileName`
- `Path filePath`
- `String GLOB`  
  _final_
- `String GLOB_WITH_BACKUP`  
  _final_
- `HytaleLogger logger`  
  _final_
- `Path newPath`
- `T> object2ObjectOpenHashMap`
- `ObjectArrayList<String> objectArrayList`
- `Path path`  
  _final_
- `DirectoryStream<Path> paths`
- `DirectoryStream<Path> paths`
- `DirectoryStream<Path> paths`
- `DirectoryStream<Path> paths`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `catch(IOException iOException)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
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
- **ctor** `delete(path)`
- **method** `public DiskDataStore(@Nonnull String path, BuilderCodec<T> codec)`
- **ctor** `encode(value, extraInfo)`
- **ctor** `for(Path oldPath : paths)`
- **ctor** `for(Path path : paths)`
- **ctor** `for(Path path : paths)`
- **ctor** `get("DataStore|" + path)`
- **ctor** `get()`
- **method** `Path getBackupPathFromId(@Nonnull Path path, String id)`  
  _static_
- **method** `BuilderCodec<T> getCodec()`  
  _public_
- **method** `String getIdFromPath(@Nonnull Path path)`  
  _static_
- **method** `Path getPath()`  
  _public_
- **ctor** `getPathFromId(this.path, id)`
- **method** `Path getPathFromId(@Nonnull Path path, String id)`  
  _static_
- **ctor** `join()`
- **ctor** `length()`
- **method** `List<String> list()`  
  _public_
- **method** `T load(String id)`  
  _public_
- **method** `T load0(@Nonnull Path path)`  
  _protected_
- **method** `T> loadAll()`
- **ctor** `log("Failed to migrate files form .bson to .json!")`
- **ctor** `logOrThrowValidatorExceptions(this.logger)`
- **ctor** `move(oldPath, newPath, new java.nio.file.CopyOption[0])`
- **ctor** `newDirectoryStream(this.path, "*.bson")`
- **ctor** `newDirectoryStream(this.path, "*.json")`
- **ctor** `newDirectoryStream(this.path, "*.json")`
- **ctor** `newDirectoryStream(this.path, "*.{json,json.bak}")`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `void remove(String id)`  
  _public_
- **method** `void removeAll()`  
  _public_
- **ctor** `resolve(path)`
- **ctor** `resolve(id + ".json")`
- **ctor** `resolve(id + ".json.bak")`
- **method** `void save(String id, T value)`  
  _public_
- **ctor** `toString()`


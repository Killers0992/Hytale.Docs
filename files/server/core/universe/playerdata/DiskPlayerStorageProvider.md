# server/core/universe/playerdata/DiskPlayerStorageProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/playerdata/DiskPlayerStorageProvider.java`

## Types

### class `DiskPlayerStorageProvider`

```java
public class DiskPlayerStorageProvider implements PlayerStorageProvider /* */
```

#### Fields

- `BuilderCodec<DiskPlayerStorageProvider> CODEC`  
  _final_
- `BsonDocument document`
- `Path file`
- `Path file`
- `Path file`
- `String FILE_EXTENSION`  
  _final_
- `String ID`  
  _final_
- `return null`
- `return null`
- `Path path`  
  _private_
- `Path path`  
  _final_
- `Set<UUID> set`
- `return set`
- `Stream<Path> stream`
- `throw throwable`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **method** `new BsonDocument()`
- **ctor** `build()`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `deleteIfExists(file)`
- **ctor** `deserialize(bsonDocument)`
- **method** `new DiskPlayerStorage(this.path)`
- **method** `public DiskPlayerStorage(@Nonnull Path path)`
- **ctor** `failedFuture(e)`
- **method** `Path getPath()`  
  _public_
- **method** `Set<UUID> getPlayers()`  
  _public_
- **method** `PlayerStorage getPlayerStorage()`  
  _public_
- **ctor** `list(this.path)`
- **method** `CompletableFuture<Holder<EntityStore>> load(@Nonnull UUID uuid)`  
  _public_
- **method** `CompletableFuture<Void> remove(@Nonnull UUID uuid)`  
  _public_
- **ctor** `resolve("players")`
- **method** `new RuntimeException("Failed to create players directory", e)`
- **method** `CompletableFuture<Void> save(@Nonnull UUID uuid, @Nonnull Holder<EntityStore> holder)`  
  _public_
- **ctor** `serialize(holder)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `writeDocument(file, document)`

### class `DiskPlayerStorage`

```java
static class DiskPlayerStorage implements PlayerStorage /* */
```

#### Fields

- `BsonDocument document`
- `Path file`
- `Path file`
- `Path file`
- `String FILE_EXTENSION`  
  _final_
- `return null`
- `return null`
- `Path path`  
  _final_
- `Set<UUID> set`
- `return set`
- `Stream<Path> stream`
- `throw throwable`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **method** `new BsonDocument()`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `deleteIfExists(file)`
- **ctor** `deserialize(bsonDocument)`
- **method** `public DiskPlayerStorage(@Nonnull Path path)`
- **ctor** `failedFuture(e)`
- **method** `Set<UUID> getPlayers()`  
  _public_
- **ctor** `list(this.path)`
- **method** `CompletableFuture<Holder<EntityStore>> load(@Nonnull UUID uuid)`  
  _public_
- **method** `CompletableFuture<Void> remove(@Nonnull UUID uuid)`  
  _public_
- **method** `new RuntimeException("Failed to create players directory", e)`
- **method** `CompletableFuture<Void> save(@Nonnull UUID uuid, @Nonnull Holder<EntityStore> holder)`  
  _public_
- **ctor** `serialize(holder)`
- **ctor** `toString()`
- **ctor** `writeDocument(file, document)`


# server/core/universe/world/storage/resources/DiskResourceStorageProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/resources/DiskResourceStorageProvider.java`

## Types

### class `DiskResourceStorageProvider`

```java
public class DiskResourceStorageProvider implements IResourceStorageProvider
```

#### Fields

- `BasicFileAttributes attributes`
- `Path chunkStorePath`
- `BuilderCodec<T> codec`
- `BuilderCodec<T> codec`
- `BuilderCodec<DiskResourceStorageProvider> CODEC`  
  _final_
- `BsonDocument document`
- `Path entityStorePath`
- `ExtraInfo extraInfo`
- `Path file`
- `Path file`
- `Path file`
- `String FILE_EXTENSION`  
  _final_
- `String id`
- `String id`
- `String id`
- `String ID`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `String path`  
  _private_
- `Path path`  
  _final_
- `Resource resource`
- `Path resourcesPath`

#### Methods / Constructors

- **ctor** `asDocument()`
- **ctor** `build()`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException ignored)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `createResource(resourceType)`
- **ctor** `createResource(resourceType)`
- **ctor** `createResource(resourceType)`
- **ctor** `createResource(resourceType)`
- **ctor** `deleteDirectory(chunkStorePath)`
- **ctor** `deleteDirectory(entityStorePath)`
- **ctor** `deleteIfExists(file)`
- **method** `public DiskResourceStorage(@Nonnull Path path)`
- **ctor** `failedFuture(e)`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **method** `String getPath()`  
  _public_
- **ctor** `getResourceCodec(resourceType)`
- **ctor** `getResourceCodec(resourceType)`
- **ctor** `getResourceId(resourceType)`
- **ctor** `getResourceId(resourceType)`
- **ctor** `getResourceId(resourceType)`
- **method** `IResourceStorage getResourceStorage(@Nonnull World world)`
- **method** `CompletableFuture<T> load(@Nonnull Store<ECS_TYPE> store, @Nonnull ComponentRegistry.Data<ECS_TYPE> data, @Nonnull ResourceType<ECS_TYPE, T> resourceType)`
- **ctor** `log("File '%s' was not found, using the default file", file)`
- **ctor** `log("Error loading file %s, file was found to be entirely empty, using the default file", file)`
- **ctor** `log("Failed to load resource from %s, using default", file)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **method** `void migrateFiles(@Nonnull World world)`  
  _static_
- **ctor** `moveDirectoryContents(chunkStorePath, resourcesPath, new CopyOption[] { StandardCopyOption.REPLACE_EXISTING })`
- **ctor** `moveDirectoryContents(entityStorePath, resourcesPath, new CopyOption[] { StandardCopyOption.REPLACE_EXISTING })`
- **ctor** `readAttributes(file, BasicFileAttributes.class, new java.nio.file.LinkOption[0])`
- **method** `CompletableFuture<Void> remove(@Nonnull Store<ECS_TYPE> store, @Nonnull ComponentRegistry.Data<ECS_TYPE> data, @Nonnull ResourceType<ECS_TYPE, T> resourceType)`
- **ctor** `resolve("resources")`
- **ctor** `resolve("chunkstore")`
- **ctor** `resolve("entitystore")`
- **ctor** `resolve(id + ".json")`
- **ctor** `resolve(id + ".json")`
- **ctor** `resolve(id + ".json")`
- **method** `new RuntimeException("Failed to migrate old chunkstore resources!", e)`
- **method** `new RuntimeException("Failed to migrate old entitystore resources!", e)`
- **method** `new RuntimeException("Failed to create Resources directory", e)`
- **method** `CompletableFuture<Void> save(@Nonnull Store<ECS_TYPE> store, @Nonnull ComponentRegistry.Data<ECS_TYPE> data, @Nonnull ResourceType<ECS_TYPE, T> resourceType, T resource)`
- **method** `String toString()`  
  _public_
- **ctor** `writeDocument(file, document)`

### class `DiskResourceStorage`

```java
static class DiskResourceStorage implements IResourceStorage
```

#### Fields

- `BasicFileAttributes attributes`
- `BuilderCodec<T> codec`
- `BuilderCodec<T> codec`
- `BsonDocument document`
- `ExtraInfo extraInfo`
- `Path file`
- `Path file`
- `Path file`
- `String FILE_EXTENSION`  
  _final_
- `String id`
- `String id`
- `String id`
- `HytaleLogger LOGGER`  
  _final_
- `Path path`  
  _final_
- `Resource resource`

#### Methods / Constructors

- **ctor** `asDocument()`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException ignored)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `createResource(resourceType)`
- **ctor** `createResource(resourceType)`
- **ctor** `createResource(resourceType)`
- **ctor** `createResource(resourceType)`
- **ctor** `deleteIfExists(file)`
- **method** `public DiskResourceStorage(@Nonnull Path path)`
- **ctor** `failedFuture(e)`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `getResourceCodec(resourceType)`
- **ctor** `getResourceCodec(resourceType)`
- **ctor** `getResourceId(resourceType)`
- **ctor** `getResourceId(resourceType)`
- **ctor** `getResourceId(resourceType)`
- **method** `CompletableFuture<T> load(@Nonnull Store<ECS_TYPE> store, @Nonnull ComponentRegistry.Data<ECS_TYPE> data, @Nonnull ResourceType<ECS_TYPE, T> resourceType)`
- **ctor** `log("File '%s' was not found, using the default file", file)`
- **ctor** `log("Error loading file %s, file was found to be entirely empty, using the default file", file)`
- **ctor** `log("Failed to load resource from %s, using default", file)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **ctor** `readAttributes(file, BasicFileAttributes.class, new java.nio.file.LinkOption[0])`
- **method** `CompletableFuture<Void> remove(@Nonnull Store<ECS_TYPE> store, @Nonnull ComponentRegistry.Data<ECS_TYPE> data, @Nonnull ResourceType<ECS_TYPE, T> resourceType)`
- **ctor** `resolve(id + ".json")`
- **ctor** `resolve(id + ".json")`
- **ctor** `resolve(id + ".json")`
- **method** `new RuntimeException("Failed to create Resources directory", e)`
- **method** `CompletableFuture<Void> save(@Nonnull Store<ECS_TYPE> store, @Nonnull ComponentRegistry.Data<ECS_TYPE> data, @Nonnull ResourceType<ECS_TYPE, T> resourceType, T resource)`
- **ctor** `writeDocument(file, document)`


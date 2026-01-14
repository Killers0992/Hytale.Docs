# server/core/universe/world/storage/resources/DiskResourceStorageProvider$DiskResourceStorage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/resources/DiskResourceStorageProvider$DiskResourceStorage.java`

## Types

### class `DiskResourceStorage`

```java
public class DiskResourceStorage implements IResourceStorage /* */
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


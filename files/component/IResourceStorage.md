# component/IResourceStorage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/IResourceStorage.java`
- **Package:** `com.hypixel.hytale.component`

## Imports

- `java.util.concurrent.CompletableFuture`
- `javax.annotation.Nonnull`

## Types

### interface `IResourceStorage`

```java
public interface IResourceStorage
```

#### Methods / Constructors

- **method** `CompletableFuture<T> load(@Nonnull Store<ECS_TYPE> paramStore, @Nonnull ComponentRegistry.Data<ECS_TYPE> paramData, @Nonnull ResourceType<ECS_TYPE, T> paramResourceType)`
- **method** `CompletableFuture<Void> remove(@Nonnull Store<ECS_TYPE> paramStore, @Nonnull ComponentRegistry.Data<ECS_TYPE> paramData, @Nonnull ResourceType<ECS_TYPE, T> paramResourceType)`
- **method** `CompletableFuture<Void> save(@Nonnull Store<ECS_TYPE> paramStore, @Nonnull ComponentRegistry.Data<ECS_TYPE> paramData, @Nonnull ResourceType<ECS_TYPE, T> paramResourceType, T paramT)`


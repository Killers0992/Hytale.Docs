# component/IComponentRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/IComponentRegistry.java`
- **Package:** `com.hypixel.hytale.component`

## Imports

- `com.hypixel.hytale.codec.builder.BuilderCodec`
- `com.hypixel.hytale.component.event.EntityEventType`
- `com.hypixel.hytale.component.event.WorldEventType`
- `com.hypixel.hytale.component.spatial.SpatialResource`
- `com.hypixel.hytale.component.spatial.SpatialStructure`
- `com.hypixel.hytale.component.system.ISystem`
- `java.util.function.Supplier`
- `javax.annotation.Nonnull`

## Types

### interface `IComponentRegistry`

```java
public interface IComponentRegistry
```

#### Methods / Constructors

- **method** `T> registerComponent(@Nonnull Class<? super T> paramClass, @Nonnull Supplier<T> paramSupplier)`
- **method** `T> registerComponent(@Nonnull Class<? super T> paramClass, @Nonnull String paramString, @Nonnull BuilderCodec<T> paramBuilderCodec)`
- **method** `T> registerEntityEventType(@Nonnull Class<? super T> paramClass)`
- **method** `T> registerResource(@Nonnull Class<? super T> paramClass, @Nonnull Supplier<T> paramSupplier)`
- **method** `T> registerResource(@Nonnull Class<? super T> paramClass, @Nonnull String paramString, @Nonnull BuilderCodec<T> paramBuilderCodec)`
- **method** `ECS_TYPE>> registerSpatialResource(@Nonnull Supplier<SpatialStructure<Ref<ECS_TYPE>>> paramSupplier)`
- **method** `void registerSystem(@Nonnull ISystem<ECS_TYPE> paramISystem)`
- **method** `SystemGroup<ECS_TYPE> registerSystemGroup()`
- **method** `T> registerSystemType(@Nonnull Class<? super T> paramClass)`
- **method** `T> registerWorldEventType(@Nonnull Class<? super T> paramClass)`


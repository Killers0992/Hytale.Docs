# component/system/System.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/System.java`

## Types

### class `System`

```java
abstract class System implements ISystem<ECS_TYPE> /* */
```

#### Fields

- `?>> componentRegistrations`
- `T> componentType`
- `return componentType`
- `T> componentType`
- `return componentType`
- `?>> resourceRegistrations`

#### Methods / Constructors

- **method** `new ComponentType()`
- **method** `?>> getComponentRegistrations()`
- **method** `?>> getResourceRegistrations()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `T> registerComponent(@Nonnull Class<? super T> tClass, @Nonnull Supplier<T> supplier)`
- **method** `return registerComponent(tClass, null, null, supplier)`
- **method** `T> registerComponent(@Nonnull Class<? super T> tClass, @Nonnull String id, @Nonnull BuilderCodec<T> codec)`
- **method** `return registerComponent(tClass, id, codec, codec::getDefaultValue)`
- **method** `T> registerComponent(@Nonnull Class<? super T> tClass, @Nullable String id, @Nullable BuilderCodec<T> codec, @Nonnull Supplier<T> supplier)`
- **method** `T> registerResource(@Nonnull Class<? super T> tClass, @Nonnull Supplier<T> supplier)`
- **method** `return registerResource(tClass, null, null, supplier)`
- **method** `T> registerResource(@Nonnull Class<? super T> tClass, @Nonnull String id, @Nonnull BuilderCodec<T> codec)`
- **method** `return registerResource(tClass, id, codec, codec::getDefaultValue)`
- **method** `T> registerResource(@Nonnull Class<? super T> tClass, @Nullable String id, @Nullable BuilderCodec<T> codec, @Nonnull Supplier<T> supplier)`
- **ctor** `requireNonNull(codec)`
- **ctor** `requireNonNull(codec)`
- **method** `new ResourceType()`


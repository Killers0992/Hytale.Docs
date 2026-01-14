# server/core/universe/world/meta/BlockStateRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/BlockStateRegistry.java`

## Types

### class `BlockStateRegistry`

```java
public class BlockStateRegistry extends Registry<BlockStateRegistration> /* */
```

#### Methods / Constructors

- **method** `public BlockStateRegistry(@Nonnull List<BooleanConsumer> registrations, BooleanSupplier precondition, String preconditionMessage)`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **method** `BlockStateRegistration registerBlockState(@Nonnull Class<T> clazz, @Nonnull String key, Codec<T> codec)`
- **method** `BlockStateRegistration registerBlockState(@Nonnull Class<T> clazz, @Nonnull String key, Codec<T> codec, Class<D> dataClass, Codec<D> dataCodec)`
- **ctor** `super(registrations, precondition, preconditionMessage, BlockStateRegistration::new)`


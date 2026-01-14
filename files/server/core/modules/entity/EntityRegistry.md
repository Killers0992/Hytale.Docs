# server/core/modules/entity/EntityRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/EntityRegistry.java`

## Types

### class `EntityRegistry`

```java
public class EntityRegistry extends Registry<EntityRegistration> /* */
```

#### Methods / Constructors

- **ctor** `checkPrecondition()`
- **method** `public EntityRegistry(@Nonnull List<BooleanConsumer> registrations, BooleanSupplier precondition, String preconditionMessage)`
- **method** `EntityRegistration registerEntity(@Nonnull String key, @Nonnull Class<T> clazz, Function<World, T> constructor, DirectDecodeCodec<T> codec)`
- **ctor** `super(registrations, precondition, preconditionMessage, EntityRegistration::new)`


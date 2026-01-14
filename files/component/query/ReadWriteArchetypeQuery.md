# component/query/ReadWriteArchetypeQuery.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/query/ReadWriteArchetypeQuery.java`

## Types

### interface `ReadWriteArchetypeQuery`

```java
public interface ReadWriteArchetypeQuery extends Query<ECS_TYPE> /* */
```

#### Methods / Constructors

- **method** `Archetype<ECS_TYPE> getReadArchetype()`
- **method** `Archetype<ECS_TYPE> getWriteArchetype()`
- **method** `boolean requiresComponentType(@Nonnull ComponentType<ECS_TYPE, ?> componentType)`  
  _default_
- **method** `boolean test(@Nonnull Archetype<ECS_TYPE> archetype)`  
  _default_
- **method** `void validate()`  
  _default_
- **ctor** `validate()`
- **ctor** `validate()`
- **method** `void validateRegistry(ComponentRegistry<ECS_TYPE> registry)`  
  _default_
- **ctor** `validateRegistry(registry)`
- **ctor** `validateRegistry(registry)`


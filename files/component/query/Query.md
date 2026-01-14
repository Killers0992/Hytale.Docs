# component/query/Query.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/query/Query.java`

## Types

### interface `Query`

```java
public interface Query
```

#### Methods / Constructors

- **method** `AndQuery<ECS_TYPE> and(Query<ECS_TYPE>... queries)`
- **method** `AnyQuery<ECS_TYPE> any()`
- **method** `NotQuery<ECS_TYPE> not(Query<ECS_TYPE> query)`
- **method** `OrQuery<ECS_TYPE> or(Query<ECS_TYPE>... queries)`
- **method** `boolean requiresComponentType(ComponentType<ECS_TYPE, ?> paramComponentType)`
- **method** `boolean test(Archetype<ECS_TYPE> paramArchetype)`
- **method** `void validate()`
- **method** `void validateRegistry(ComponentRegistry<ECS_TYPE> paramComponentRegistry)`


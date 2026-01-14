# component/query/AndQuery.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/query/AndQuery.java`

## Types

### class `AndQuery`

```java
public class AndQuery implements Query<ECS_TYPE> /* */
```

#### Fields

- `return false`
- `return false`
- `Query<ECS_TYPE>[] queries`  
  _final_
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public AndQuery(Query<ECS_TYPE>... queries)`
- **ctor** `for(Query<ECS_TYPE> query : this.queries)`
- **ctor** `for(Query<ECS_TYPE> query : this.queries)`
- **method** `boolean requiresComponentType(ComponentType<ECS_TYPE, ?> componentType)`  
  _public_
- **method** `boolean test(Archetype<ECS_TYPE> archetype)`  
  _public_
- **method** `void validate()`  
  _public_
- **ctor** `validate()`
- **method** `void validateRegistry(ComponentRegistry<ECS_TYPE> registry)`  
  _public_
- **ctor** `validateRegistry(registry)`


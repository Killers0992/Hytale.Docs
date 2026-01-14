# component/query/ExactArchetypeQuery.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/query/ExactArchetypeQuery.java`

## Types

### class `ExactArchetypeQuery`

```java
public class ExactArchetypeQuery implements Query<ECS_TYPE> /* */
```

#### Fields

- `Archetype<ECS_TYPE> archetype`  
  _final_

#### Methods / Constructors

- **ctor** `equals(this.archetype)`
- **method** `public ExactArchetypeQuery(Archetype<ECS_TYPE> archetype)`
- **method** `Archetype<ECS_TYPE> getArchetype()`  
  _public_
- **method** `boolean requiresComponentType(@Nonnull ComponentType<ECS_TYPE, ?> componentType)`  
  _public_
- **ctor** `requiresComponentType(componentType)`
- **method** `boolean test(@Nonnull Archetype<ECS_TYPE> archetype)`  
  _public_
- **method** `void validate()`  
  _public_
- **ctor** `validate()`
- **method** `void validateRegistry(ComponentRegistry<ECS_TYPE> registry)`  
  _public_
- **ctor** `validateRegistry(registry)`


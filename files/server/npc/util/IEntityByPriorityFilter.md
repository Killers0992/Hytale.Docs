# server/npc/util/IEntityByPriorityFilter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/IEntityByPriorityFilter.java`
- **Package:** `com.hypixel.hytale.server.npc.util`

## Imports

- `com.hypixel.hytale.component.ComponentAccessor`
- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.function.predicate.TriPredicate`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `com.hypixel.hytale.server.npc.role.Role`
- `javax.annotation.Nullable`

## Types

### interface `IEntityByPriorityFilter`

```java
public interface IEntityByPriorityFilter extends TriPredicate<Ref<EntityStore>, Ref<EntityStore>, ComponentAccessor<EntityStore>>
```

#### Methods / Constructors

- **method** `void cleanup()`
- **method** `Ref<EntityStore> getHighestPriorityTarget()`
- **method** `void init(Role paramRole)`


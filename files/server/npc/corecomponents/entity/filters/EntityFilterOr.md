# server/npc/corecomponents/entity/filters/EntityFilterOr.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterOr.java`

## Types

### class `EntityFilterOr`

```java
public class EntityFilterOr extends EntityFilterMany
```

#### Fields

- `return false`
- `return true`

#### Methods / Constructors

- **method** `public EntityFilterOr(@Nonnull List<IEntityFilter> filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `super(filters)`


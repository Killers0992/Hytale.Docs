# server/npc/corecomponents/entity/filters/EntityFilterAnd.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterAnd.java`

## Types

### class `EntityFilterAnd`

```java
public class EntityFilterAnd extends EntityFilterMany
```

#### Fields

- `return false`
- `return true`

#### Methods / Constructors

- **method** `public EntityFilterAnd(@Nonnull List<IEntityFilter> filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `super(filters)`


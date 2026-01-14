# server/npc/corecomponents/entity/filters/EntityFilterNPCGroup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterNPCGroup.java`

## Types

### class `EntityFilterNPCGroup`

```java
public class EntityFilterNPCGroup extends EntityFilterBase /* */
```

#### Fields

- `int COST`  
  _final_
- `int[] excludeGroups`  
  _final_
- `return false`
- `int[] includeGroups`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `int cost()`  
  _public_
- **method** `public EntityFilterNPCGroup(@Nonnull BuilderEntityFilterNPCGroup builder, @Nonnull BuilderSupport support)`
- **ctor** `getExcludeGroups(support)`
- **ctor** `getIncludeGroups(support)`
- **ctor** `if(this.excludeGroups != null && this.excludeGroups.length > 0)`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_


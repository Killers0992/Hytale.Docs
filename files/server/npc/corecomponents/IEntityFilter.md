# server/npc/corecomponents/IEntityFilter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/IEntityFilter.java`

## Types

### interface `IEntityFilter`

```java
public interface IEntityFilter extends RoleStateChange, IAnnotatedComponent
```

#### Fields

- `IEntityFilter[] EMPTY_ARRAY`  
  _final_
- `int EXTREME_COST`  
  _final_
- `int HIGH_COST`  
  _final_
- `int LOW_COST`  
  _final_
- `int MID_COST`  
  _final_
- `int MINIMAL_COST`  
  _final_

#### Methods / Constructors

- **method** `int cost()`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> paramRef1, @Nonnull Ref<EntityStore> paramRef2, @Nonnull Role paramRole, @Nonnull Store<EntityStore> paramStore)`
- **method** `void prioritiseFilters(@Nonnull IEntityFilter[] filters)`  
  _static_


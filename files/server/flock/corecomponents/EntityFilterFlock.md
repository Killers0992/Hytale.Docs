# server/flock/corecomponents/EntityFilterFlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/corecomponents/EntityFilterFlock.java`

## Types

### class `EntityFilterFlock`

```java
public class EntityFilterFlock extends EntityFilterBase /* */
```

#### Fields

- `boolean checkCanJoin`  
  _final_
- `int COST`  
  _final_
- `EntityGroup> ENTITY_GROUP_COMPONENT_TYPE`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `FlockMembership> FLOCK_MEMBERSHIP_COMPONENT_TYPE`
- `FlockMembershipType flockMembership`  
  _final_
- `FlockPlayerMembership flockPlayerMembership`  
  _final_
- `Ref<EntityStore> flockReference`
- `EntityGroup group`
- `boolean leaderIsPlayer`
- `Ref<EntityStore> leaderRef`
- `FlockMembership membership`
- `Player> PLAYER_COMPONENT_TYPE`
- `int[] size`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `int cost()`  
  _public_
- **method** `public EntityFilterFlock(@Nonnull BuilderEntityFilterFlock builder)`
- **ctor** `getComponent(targetRef, FLOCK_MEMBERSHIP_COMPONENT_TYPE)`
- **ctor** `getComponent(flockReference, ENTITY_GROUP_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getFlockMembership()`
- **ctor** `getFlockPlayerMembership()`
- **ctor** `getFlockRef()`
- **ctor** `getSize()`
- **ctor** `if(membership != null)`
- **ctor** `isCheckCanJoin()`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `new MatchException(null, null)`
- **method** `new MatchException(null, null)`
- **ctor** `switch(this.flockMembership)`
- **ctor** `switch(this.flockPlayerMembership)`


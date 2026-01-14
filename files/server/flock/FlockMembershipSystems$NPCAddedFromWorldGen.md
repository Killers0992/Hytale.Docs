# server/flock/FlockMembershipSystems$NPCAddedFromWorldGen.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/FlockMembershipSystems$NPCAddedFromWorldGen.java`

## Types

### class `NPCAddedFromWorldGen`

```java
public class NPCAddedFromWorldGen extends HolderSystem<EntityStore> /* */
```

#### Fields

- `FlockMembership> flockMembershipComponentType`
- `FromWorldGen> fromWorldGenComponentType`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPreClearMarkersGroup()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `removeComponent(this.flockMembershipComponentType)`


# server/npc/systems/NPCSystems$AddedFromWorldGenSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/NPCSystems$AddedFromWorldGenSystem.java`

## Types

### class `AddedFromWorldGenSystem`

```java
public class AddedFromWorldGenSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `FromWorldGen fromWorldGenComponent`
- `FromWorldGen> fromWorldGenComponentType`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `WorldGenId> worldGenIdComponentType`

#### Methods / Constructors

- **ctor** `getComponent(this.fromWorldGenComponentType)`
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


# server/npc/systems/NPCSystems$LegacyWorldGenId.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/NPCSystems$LegacyWorldGenId.java`

## Types

### class `LegacyWorldGenId`

```java
public class LegacyWorldGenId extends HolderSystem<EntityStore> /* */
```

#### Fields

- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `int worldGenId`
- `WorldGenId> worldGenIdComponentType`

#### Methods / Constructors

- **ctor** `getComponent(this.npcComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getLegacyWorldgenId()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(worldGenId != 0)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_


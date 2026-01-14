# server/npc/systems/NPCSystems$AddedSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/NPCSystems$AddedSystem.java`

## Types

### class `AddedSystem`

```java
public class AddedSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `BlockTypeView blockTypeView`
- `NewSpawnComponent newSpawnComponent`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Role role`

#### Methods / Constructors

- **method** `public AddedSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `if(role == null)`
- **ctor** `if(reason == AddReason.SPAWN)`
- **ctor** `if(blockTypeView != null)`
- **ctor** `loaded()`
- **ctor** `log()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeBlockTypeBlackboardView()`
- **ctor** `removed()`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `unloaded()`


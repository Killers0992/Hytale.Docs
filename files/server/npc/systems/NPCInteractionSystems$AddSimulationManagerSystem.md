# server/npc/systems/NPCInteractionSystems$AddSimulationManagerSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/NPCInteractionSystems$AddSimulationManagerSystem.java`

## Types

### class `AddSimulationManagerSystem`

```java
public class AddSimulationManagerSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `NPCEntity npcComponent`
- `NPCEntity> npcEntityComponentType`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `public AddSimulationManagerSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcEntityComponentType)`
- **ctor** `getComponent(this.npcEntityComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_


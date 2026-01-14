# builtin/adventure/npcreputation/NPCReputationHolderSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/npcreputation/NPCReputationHolderSystem.java`

## Types

### class `NPCReputationHolderSystem`

```java
public class NPCReputationHolderSystem extends HolderSystem<EntityStore>
```

#### Fields

- `String[] arrayOfString`
- `byte b`
- `int i`
- `< i`
- `int index`
- `NPCEntity npcEntity`
- `NPCEntity> npcEntityComponentType`
- `String npcGroup`
- `int npcTypeIndex`
- `Query<EntityStore> query`  
  _final_
- `ReputationGroupComponent> reputationGroupComponentType`

#### Methods / Constructors

- **ctor** `getComponent(this.npcEntityComponentType)`
- **ctor** `getIndex(npcGroup)`
- **ctor** `getNPCTypeIndex()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `new IllegalArgumentException("Unknown npc group! " + npcGroup)`
- **method** `public NPCReputationHolderSystem(ComponentType<EntityStore, ReputationGroupComponent> reputationGroupComponentType, ComponentType<EntityStore, NPCEntity> npcEntityComponentType)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_


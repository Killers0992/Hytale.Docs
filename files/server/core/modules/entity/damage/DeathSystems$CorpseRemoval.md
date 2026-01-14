# server/core/modules/entity/damage/DeathSystems$CorpseRemoval.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DeathSystems$CorpseRemoval.java`

## Types

### class `CorpseRemoval`

```java
public class CorpseRemoval extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `DeferredCorpseRemoval corpseRemoval`
- `DeathComponent deathComponent`
- `InteractionChain deathInteractionChain`
- `DeferredCorpseRemoval> DEFERRED_CORPSE_REMOVAL_COMPONENT_TYPE`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **ctor** `getComponent(index, DEFERRED_CORPSE_REMOVAL_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getInteractionChain()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_


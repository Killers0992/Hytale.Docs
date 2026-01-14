# server/core/modules/interaction/system/InteractionSystems$TickInteractionManagerSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/system/InteractionSystems$TickInteractionManagerSystem.java`

## Types

### class `TickInteractionManagerSystem`

```java
public class TickInteractionManagerSystem extends EntityTickingSystem<EntityStore> /* */ implements EntityStatsSystems.StatModifyingSystem /* */ implements EntityStatsSystems.StatModifyingSystem /* */
```

#### Fields

- `InteractionManager interactionManager`
- `InteractionManager> interactionManagerComponent`
- `HytaleLogger LOGGER`  
  _final_
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`
- `ObjectList<SyncInteractionChain> syncPackets`

#### Methods / Constructors

- **ctor** `catch(Throwable e)`
- **ctor** `clear()`
- **ctor** `forEnclosingClass()`
- **ctor** `getComponent(index, this.interactionManagerComponent)`
- **ctor** `getGatherDamageGroup()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getInteractionManagerComponent()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getSyncPackets()`
- **ctor** `log("Exception while ticking entity interactions! Removing!")`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tick(ref, commandBuffer, dt)`


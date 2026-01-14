# server/npc/systems/NPCSystems$AddedFromExternalSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/NPCSystems$AddedFromExternalSystem.java`

## Types

### class `AddedFromExternalSystem`

```java
public class AddedFromExternalSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `Archetype<EntityStore> archetype`
- `Vector3f bodyRotation`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `boolean fromWorldGen`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **method** `public AddedFromExternalSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`
- **ctor** `getArchetype(ref)`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **ctor** `getComponent(ref, this.transformComponentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPreClearMarkersGroup()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRotation()`
- **ctor** `if(fromWorldGen)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_


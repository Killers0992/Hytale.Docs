# server/npc/systems/RoleSystems$PreBehaviourSupportTickSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/RoleSystems$PreBehaviourSupportTickSystem.java`

## Types

### class `PreBehaviourSupportTickSystem`

```java
public class PreBehaviourSupportTickSystem extends SteppableTickingSystem /* */
```

#### Fields

- `Ref[] arrayOfRef`
- `DeathComponent deathComponent`
- `DeathComponent> deathComponentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `int i`
- `MarkedEntitySupport markedEntitySupport`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Player playerComponent`
- `Player> playerComponentType`
- `PlayerSettings playerSettingsComponent`
- `Role role`
- `Ref<EntityStore> targetReference`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clearOnceIfNeeded()`
- **ctor** `for(int i = 0; i < arrayOfRef.length; i++)`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponent(targetReference, this.playerComponentType)`
- **ctor** `getComponent(targetReference, this.deathComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEntityTargets()`
- **ctor** `getMarkedEntitySupport()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `if(deathComponent != null)`
- **ctor** `invalidateCachedHorizontalSpeedMultiplier()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `public PreBehaviourSupportTickSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_


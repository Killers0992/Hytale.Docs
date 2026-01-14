# server/npc/systems/RoleSystems$BehaviourTickSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/RoleSystems$BehaviourTickSystem.java`

## Types

### class `BehaviourTickSystem`

```java
public class BehaviourTickSystem extends TickingSystem<EntityStore> /* */
```

#### Fields

- `boolean benchmarking`
- `List<Ref<EntityStore>> entities`
- `Frozen> frozenComponentType`
- `int index`
- `boolean isAllNpcFrozen`
- `NewSpawnComponent> newSpawnComponentType`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Role role`
- `long start`
- `StepComponent stepComponent`
- `StepComponent> stepComponentType`
- `float tickLength`
- `World world`

#### Methods / Constructors

- **method** `public BehaviourTickSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType, @Nonnull ComponentType<EntityStore, StepComponent> stepComponentType)`
- **ctor** `catch(NullPointerException|IllegalArgumentException|IllegalStateException e)`
- **ctor** `clear()`
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **ctor** `for(Ref<EntityStore> entityReference : entities)`
- **ctor** `get()`
- **ctor** `getComponent(entityReference, this.stepComponentType)`
- **ctor** `getComponent(entityReference, this.npcComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getRole()`
- **ctor** `getTickLength()`
- **ctor** `getWorld()`
- **ctor** `if(benchmarking)`
- **ctor** `isAllNPCFrozen()`
- **ctor** `isBenchmarkingRole()`
- **ctor** `nanoTime()`
- **ctor** `removeEntity(entityReference, RemoveReason.REMOVE)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(entityReference, tickLength, store)`
- **ctor** `tick(entityReference, tickLength, store)`


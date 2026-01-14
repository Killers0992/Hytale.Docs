# server/npc/systems/StateEvaluatorSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/StateEvaluatorSystem.java`

## Types

### class `StateEvaluatorSystem`

```java
public class StateEvaluatorSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `StateOption action`
- `Evaluator<StateOption>.OptionHolder chosenOption`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EvaluationContext evaluationContext`
- `HytaleLogger.Api logContext`
- `HytaleLogger LOGGER`  
  _final_
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `Role role`
- `StateEvaluator stateEvaluator`
- `StateEvaluator> stateEvaluatorComponent`
- `StateSupport stateSupport`
- `int targetState`
- `int targetSubState`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `evaluate(index, archetypeChunk, commandBuffer, evaluationContext)`
- **ctor** `forEnclosingClass()`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponent(index, this.stateEvaluatorComponent)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEvaluationContext()`
- **ctor** `getOption()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `getStateIndex()`
- **ctor** `getStateSupport()`
- **ctor** `getSubStateIndex()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `onStateSwitched()`
- **ctor** `prepareEvaluationContext(evaluationContext)`
- **ctor** `reset()`
- **method** `public StateEvaluatorSystem(@Nonnull ComponentType<EntityStore, StateEvaluator> stateEvaluatorComponent, @Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_


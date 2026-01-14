# builtin/npccombatactionevaluator/CombatActionEvaluatorSystems$EvaluatorTick.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/CombatActionEvaluatorSystems$EvaluatorTick.java`

## Types

### class `EvaluatorTick`

```java
public class EvaluatorTick extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `MotionController activeMotionController`
- `HytaleLogger.Api api`
- `HytaleLogger.Api api`
- `HytaleLogger.Api api`
- `HytaleLogger.Api api`
- `String attack`
- `String[] basicAttackOptions`
- `CombatActionEvaluatorConfig.BasicAttacks basicAttacks`
- `CombatActionEvaluator.CombatOptionHolder combatOptionHolder`
- `CombatActionEvaluator> componentType`
- `HytaleLogger.Api context`
- `CombatActionEvaluator.CombatOptionHolder currentAction`
- `String currentBasicAttack`
- `int currentState`
- `List<Evaluator<CombatActionOption>.OptionHolder> currentStateOptions`
- `int currentSubState`
- `DamageMemory damageMemory`
- `DamageMemory damageMemory1`
- `DamageMemory> damageMemoryComponentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EvaluationContext evaluationContext`
- `CombatActionEvaluator evaluatorComponent`
- `return false`
- `double minRunUtility`
- `int nextAttackIndex`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Int2ObjectMap<List<Evaluator<CombatActionOption>.OptionHolder>> optionLists`
- `Player> playerComponentType`
- `Vector3d position`
- `double[] postExecutionDistanceRange`
- `Ref<EntityStore> primaryTargetRef`
- `Query<EntityStore> query`  
  _final_
- `Role role`
- `CombatActionEvaluator.RunOption runOption`
- `StateSupport stateSupport`
- `TargetMemory targetMemoryComponent`
- `TargetMemory> targetMemoryComponentType`
- `Player targetPlayerComponent`
- `Vector3d targetPosition`
- `Vector3d targetPosition`
- `Ref<EntityStore> targetRef`
- `Ref<EntityStore> targetRef`
- `TransformComponent targetTransformComponent`
- `TransformComponent targetTransformComponent`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `double utility`
- `ValueStore valueStoreComponent`
- `ValueStore> valueStoreComponentType`

#### Methods / Constructors

- **ctor** `at(Level.FINEST)`
- **ctor** `at(Level.FINEST)`
- **ctor** `at(Level.FINEST)`
- **ctor** `at(Level.FINEST)`
- **ctor** `at(Level.FINEST)`
- **ctor** `clearCurrentBasicAttack()`
- **ctor** `clearPrimaryTarget()`
- **ctor** `clearPrimaryTarget()`
- **ctor** `clearRecentDamage()`
- **ctor** `clearTotalDamage()`
- **ctor** `completeCurrentAction(true, true)`
- **ctor** `consumePostExecutionDistanceRange()`
- **method** `public EvaluatorTick(ComponentType<EntityStore, CombatActionEvaluator> componentType, ComponentType<EntityStore, TargetMemory> targetMemoryComponentType, ComponentType<EntityStore, DamageMemory> damageMemoryComponentType)`
- **ctor** `get(currentSubState)`
- **ctor** `getActiveMotionController()`
- **ctor** `getAttacks()`
- **ctor** `getBasicAttacks(currentSubState)`
- **ctor** `getClosestHostile()`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.damageMemoryComponentType)`
- **ctor** `getComponent(index, this.valueStoreComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(primaryTargetRef, this.transformComponentType)`
- **ctor** `getComponent(index, this.targetMemoryComponentType)`
- **ctor** `getComponent(targetRef, this.transformComponentType)`
- **ctor** `getComponent(targetRef, this.playerComponentType)`
- **ctor** `getComponent(index, this.damageMemoryComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getCurrentAction()`
- **ctor** `getCurrentAction()`
- **ctor** `getCurrentBasicAttack()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEvaluationContext()`
- **ctor** `getMinRunUtility()`
- **ctor** `getNextBasicAttackIndex()`
- **ctor** `getOptionsBySubState()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPrimaryTarget()`
- **ctor** `getPrimaryTarget()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `getRunOption()`
- **ctor** `getStateIndex()`
- **ctor** `getStateSupport()`
- **ctor** `getSubStateIndex()`
- **ctor** `if(postExecutionDistanceRange != null)`
- **ctor** `if(basicAttacks != null)`
- **ctor** `if(currentBasicAttack != null)`
- **ctor** `if(targetRef == null)`
- **ctor** `if(targetRef != null)`
- **ctor** `if(nextAttackIndex >= basicAttackOptions.length)`
- **ctor** `if(currentAction != null)`
- **ctor** `if(utility < minRunUtility)`
- **ctor** `if(damageMemory != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `of(new ComponentType[] { componentType, targetMemoryComponentType, this.npcComponentType, this.valueStoreComponentType, this.transformComponentType })`
- **ctor** `requireNonNull(basicAttacks)`
- **ctor** `reset()`
- **ctor** `selectNextCombatAction(index, archetypeChunk, commandBuffer, role, valueStoreComponent)`
- **ctor** `setActiveOptions(currentStateOptions)`
- **ctor** `setBasicAttackTarget(targetRef)`
- **ctor** `setCurrentBasicAttackSet(currentSubState, basicAttacks)`
- **ctor** `setCurrentBasicAttackSet(currentSubState, null)`
- **ctor** `setMinimumUtility(minRunUtility)`
- **ctor** `setMinimumWeightCoefficient(0.0D)`
- **ctor** `setNextBasicAttackIndex(nextAttackIndex)`
- **ctor** `terminateCurrentAction()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tickBasicAttackCoolDown(dt)`


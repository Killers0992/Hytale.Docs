# builtin/npccombatactionevaluator/CombatActionEvaluatorSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/CombatActionEvaluatorSystems.java`

## Types

### class `CombatActionEvaluatorSystems`

```java
public class CombatActionEvaluatorSystems
```

#### Fields

- `MotionController activeMotionController`
- `HytaleLogger.Api api`
- `HytaleLogger.Api api`
- `HytaleLogger.Api api`
- `HytaleLogger.Api api`
- `String attack`
- `BalanceAsset balancingAsset`
- `String[] basicAttackOptions`
- `CombatActionEvaluatorConfig.BasicAttacks basicAttacks`
- `CombatBalanceAsset combatBalance`
- `CombatActionEvaluatorSystems.CombatConstructionData> combatConstructionDataComponentType`
- `CombatActionEvaluator.CombatOptionHolder combatOptionHolder`
- `String combatState`  
  _protected_
- `NPCEntity> componentType`
- `CombatActionEvaluator> componentType`
- `CombatActionEvaluatorSystems.CombatConstructionData constructionData`
- `HytaleLogger.Api context`
- `CombatActionEvaluator.CombatOptionHolder currentAction`
- `String currentBasicAttack`
- `int currentState`
- `List<Evaluator<CombatActionOption>.OptionHolder> currentStateOptions`
- `int currentSubState`
- `DamageMemory damageMemory`
- `DamageMemory damageMemory1`
- `DamageMemory> damageMemoryComponentType`
- `CombatConstructionData data`
- `return data`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EvaluationContext evaluationContext`
- `CombatActionEvaluator evaluator`
- `CombatActionEvaluator evaluatorComponent`
- `return false`
- `HytaleLogger LOGGER`  
  _final_
- `int markedTargetSlot`  
  _protected_
- `int maxRangeSlot`  
  _protected_
- `int minRangeSlot`  
  _protected_
- `double minRunUtility`
- `int nextAttackIndex`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Int2ObjectMap<List<Evaluator<CombatActionOption>.OptionHolder>> optionLists`
- `Player> playerComponentType`
- `Vector3d position`
- `int positioningAngleSlot`  
  _protected_
- `double[] postExecutionDistanceRange`
- `Ref<EntityStore> primaryTargetRef`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Role role`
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

- **ctor** `addExternalPositionCacheRegistration(evaluator::setupNPC)`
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
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `new CombatConstructionData()`
- **ctor** `completeCurrentAction(true, true)`
- **ctor** `consumePostExecutionDistanceRange()`
- **method** `public EvaluatorTick(ComponentType<EntityStore, CombatActionEvaluator> componentType, ComponentType<EntityStore, TargetMemory> targetMemoryComponentType, ComponentType<EntityStore, DamageMemory> damageMemoryComponentType)`
- **ctor** `forEnclosingClass()`
- **ctor** `get(currentSubState)`
- **ctor** `getActiveMotionController()`
- **ctor** `getAttacks()`
- **ctor** `getBasicAttacks(currentSubState)`
- **ctor** `getClosestHostile()`
- **ctor** `getCombatConstructionDataComponentType()`
- **method** `String getCombatState()`  
  _public_
- **ctor** `getComponent(this.combatConstructionDataComponentType)`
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
- **ctor** `getComponentType()`
- **method** `CombatConstructionData> getComponentType()`
- **ctor** `getCurrentAction()`
- **ctor** `getCurrentAction()`
- **ctor** `getCurrentBasicAttack()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEvaluationContext()`
- **method** `int getMarkedTargetSlot()`  
  _public_
- **method** `int getMaxRangeSlot()`  
  _public_
- **method** `int getMinRangeSlot()`  
  _public_
- **ctor** `getMinRunUtility()`
- **ctor** `getNextBasicAttackIndex()`
- **ctor** `getOptionsBySubState()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **method** `int getPositioningAngleSlot()`  
  _public_
- **ctor** `getPrimaryTarget()`
- **ctor** `getPrimaryTarget()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `getRole()`
- **ctor** `getRunOption()`
- **ctor** `getStateIndex()`
- **ctor** `getStateSupport()`
- **ctor** `getSubStateIndex()`
- **ctor** `if(balancingAsset instanceof CombatBalanceAsset)`
- **ctor** `if(postExecutionDistanceRange != null)`
- **ctor** `if(basicAttacks != null)`
- **ctor** `if(currentBasicAttack != null)`
- **ctor** `if(targetRef == null)`
- **ctor** `if(targetRef != null)`
- **ctor** `if(nextAttackIndex >= basicAttackOptions.length)`
- **ctor** `if(currentAction != null)`
- **ctor** `if(utility < minRunUtility)`
- **ctor** `if(damageMemory != null)`
- **method** `new IllegalStateException("Cannot have more than one combat state in an NPC!")`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `of(new ComponentType[] { componentType, targetMemoryComponentType, this.npcComponentType, this.valueStoreComponentType, this.transformComponentType })`
- **method** `public OnAdded(ComponentType<EntityStore, CombatActionEvaluatorSystems.CombatConstructionData> combatConstructionDataComponentType)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `removeComponent(this.combatConstructionDataComponentType)`
- **ctor** `requireNonNull(evaluator)`
- **ctor** `requireNonNull(basicAttacks)`
- **ctor** `reset()`
- **ctor** `selectNextCombatAction(index, archetypeChunk, commandBuffer, role, valueStoreComponent)`
- **ctor** `setActiveOptions(currentStateOptions)`
- **ctor** `setBasicAttackTarget(targetRef)`
- **method** `void setCombatState(String state)`  
  _public_
- **ctor** `setCurrentBasicAttackSet(currentSubState, basicAttacks)`
- **ctor** `setCurrentBasicAttackSet(currentSubState, null)`
- **method** `void setMarkedTargetSlot(int markedTargetSlot)`  
  _public_
- **method** `void setMaxRangeSlot(int maxRangeSlot)`  
  _public_
- **ctor** `setMinimumUtility(minRunUtility)`
- **ctor** `setMinimumWeightCoefficient(0.0D)`
- **method** `void setMinRangeSlot(int minRangeSlot)`  
  _public_
- **ctor** `setNextBasicAttackIndex(nextAttackIndex)`
- **method** `void setPositioningAngleSlot(int positioningAngleSlot)`  
  _public_
- **ctor** `setupNPC(holder)`
- **ctor** `terminateCurrentAction()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tickBasicAttackCoolDown(dt)`

### class `OnAdded`

```java
static class OnAdded extends HolderSystem<EntityStore> /* */
```

#### Fields

- `BalanceAsset balancingAsset`
- `CombatBalanceAsset combatBalance`
- `CombatActionEvaluatorSystems.CombatConstructionData> combatConstructionDataComponentType`
- `NPCEntity> componentType`
- `CombatActionEvaluatorSystems.CombatConstructionData constructionData`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `CombatActionEvaluator evaluator`
- `Query<EntityStore> query`  
  _final_
- `Role role`

#### Methods / Constructors

- **ctor** `addExternalPositionCacheRegistration(evaluator::setupNPC)`
- **ctor** `getComponent(this.combatConstructionDataComponentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `if(balancingAsset instanceof CombatBalanceAsset)`
- **method** `public OnAdded(ComponentType<EntityStore, CombatActionEvaluatorSystems.CombatConstructionData> combatConstructionDataComponentType)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `removeComponent(this.combatConstructionDataComponentType)`
- **ctor** `requireNonNull(evaluator)`
- **ctor** `setupNPC(holder)`

### class `EvaluatorTick`

```java
static class EvaluatorTick extends EntityTickingSystem<EntityStore> /* */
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

### class `CombatConstructionData`

```java
static class CombatConstructionData implements Component<EntityStore> /* */
```

#### Fields

- `String combatState`  
  _protected_
- `CombatConstructionData data`
- `return data`
- `int markedTargetSlot`  
  _protected_
- `int maxRangeSlot`  
  _protected_
- `int minRangeSlot`  
  _protected_
- `int positioningAngleSlot`  
  _protected_

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `new CombatConstructionData()`
- **ctor** `getCombatConstructionDataComponentType()`
- **method** `String getCombatState()`  
  _public_
- **method** `CombatConstructionData> getComponentType()`
- **method** `int getMarkedTargetSlot()`  
  _public_
- **method** `int getMaxRangeSlot()`  
  _public_
- **method** `int getMinRangeSlot()`  
  _public_
- **method** `int getPositioningAngleSlot()`  
  _public_
- **method** `new IllegalStateException("Cannot have more than one combat state in an NPC!")`
- **method** `void setCombatState(String state)`  
  _public_
- **method** `void setMarkedTargetSlot(int markedTargetSlot)`  
  _public_
- **method** `void setMaxRangeSlot(int maxRangeSlot)`  
  _public_
- **method** `void setMinRangeSlot(int minRangeSlot)`  
  _public_
- **method** `void setPositioningAngleSlot(int positioningAngleSlot)`  
  _public_


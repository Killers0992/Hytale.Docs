# builtin/npccombatactionevaluator/corecomponents/ActionCombatAbility.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/corecomponents/ActionCombatAbility.java`

## Types

### class `ActionCombatAbility`

```java
public class ActionCombatAbility extends ActionBase
```

#### Fields

- `AimingData aimingData`
- `AimingData aimingData`
- `AimingData aimingData`
- `AimingData aimingDataInfo`
- `String attack`  
  _protected_
- `BallisticData ballisticData`
- `DoubleParameterProvider cachedPositioningAngleProvider`  
  _protected_
- `InteractionChain chain`
- `double chargeDistance`
- `SingleCollector<BallisticData> collector`
- `CombatActionEvaluator combatActionEvaluator`
- `CombatActionEvaluator combatActionEvaluatorComponent`
- `CombatActionEvaluator> COMPONENT_TYPE`
- `InteractionContext context`
- `boolean damageFriendlies`
- `float difference`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `HeadRotation headRotationComponent`
- `int id`  
  _final_
- `boolean initialised`  
  _protected_
- `InteractionManager interactionManagerComponent`
- `IInteractionSimulationHandler interactionSimulationHandler`
- `InteractionType interactionType`
- `double meleeConeAngle`  
  _final_
- `String nextAttack`
- `NPCInteractionSimulationHandler npcInteractionSimulationHandler`
- `ParameterProvider parameterProvider`
- `float POSITIONING_ANGLE_THRESHOLD`  
  _final_
- `double positioningAngle`
- `int positioningAngleProviderSlot`  
  _final_
- `boolean requireAiming`
- `Vector3f rotation`
- `float selfYaw`
- `Ref<EntityStore> target`
- `Vector3d targetPosition`
- `TransformComponent targetTransformComponent`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `return true`

#### Methods / Constructors

- **method** `public ActionCombatAbility(@Nonnull BuilderActionCombatAbility builder, @Nonnull BuilderSupport builderSupport)`
- **method** `void activate(Role role, @Nullable InfoProvider infoProvider)`  
  _public_
- **ctor** `activate(role, infoProvider)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `clearSolution()`
- **ctor** `clearSolution()`
- **ctor** `clearSolution()`
- **ctor** `completeCurrentAction(false, true)`
- **method** `void deactivate(Role role, @Nullable InfoProvider infoProvider)`  
  _public_
- **ctor** `deactivate(role, infoProvider)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `get()`
- **ctor** `getChargeDistance()`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(target, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getCurrentAttack()`
- **ctor** `getCurrentInteractionType()`
- **ctor** `getDoubleParameter()`
- **ctor** `getInteractionSimulationHandler()`
- **ctor** `getNextAttackIndex()`
- **ctor** `getParameterProvider(this.positioningAngleProviderSlot)`
- **ctor** `getParameterSlot("PositioningAngle")`
- **ctor** `getPassedExtraInfo(AimingData.class)`
- **ctor** `getPassedExtraInfo(AimingData.class)`
- **ctor** `getPosition()`
- **ctor** `getResult()`
- **ctor** `getRotation()`
- **ctor** `if(!this.initialised)`
- **ctor** `if(sensorInfo != null)`
- **ctor** `if(parameterProvider instanceof DoubleParameterProvider)`
- **ctor** `if(requireAiming && aimingData != null)`
- **ctor** `if(ballisticData != null)`
- **ctor** `if(chargeDistance > 0.0D)`
- **ctor** `if(this.cachedPositioningAngleProvider != null)`
- **ctor** `if(positioningAngle != Double.MAX_VALUE)`
- **ctor** `if(interactionSimulationHandler instanceof NPCInteractionSimulationHandler)`
- **ctor** `queueExecuteChain(chain)`
- **ctor** `release()`
- **ctor** `requireBallistic(ballisticData)`
- **ctor** `requireCloseCombat()`
- **ctor** `requiresAiming()`
- **ctor** `setChargeDistance(chargeDistance)`
- **ctor** `setDesiredHitAngle(0.2617993950843811D)`
- **ctor** `setExecutingAttack(chain, damageFriendlies, 0.0D)`
- **ctor** `setHaveAttacked(true)`
- **ctor** `setUseFlatTrajectory(true)`
- **ctor** `shouldDamageFriendlies()`
- **ctor** `tryClaim(this.id)`


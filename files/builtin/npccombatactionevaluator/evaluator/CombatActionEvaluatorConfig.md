# builtin/npccombatactionevaluator/evaluator/CombatActionEvaluatorConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/evaluator/CombatActionEvaluatorConfig.java`

## Types

### class `CombatActionEvaluatorConfig`

```java
public class CombatActionEvaluatorConfig
```

#### Fields

- `ActionSet> actionSets`
- `String[] attacks`  
  _protected_
- `String> availableActions`
- `CombatActionEvaluatorConfig.BasicAttacks basicAttacks`  
  _protected_
- `BuilderCodec<CombatActionEvaluatorConfig> CODEC`  
  _final_
- `BuilderCodec<ActionSet> CODEC`  
  _final_
- `BuilderCodec<BasicAttacks> CODEC`  
  _final_
- `String[] combatActions`  
  _protected_
- `double[] cooldownRange`  
  _protected_
- `boolean damageFriendlies`  
  _protected_
- `double[] DEFAULT_PREDICTABILITY_RANGE`  
  _final_
- `String> interactionVars`
- `double maxRange`  
  _protected_
- `double maxRangeSquared`  
  _protected_
- `double minActionUtility`  
  _protected_
- `double minRunUtility`  
  _protected_
- `double[] predictabilityRange`  
  _protected_
- `boolean randomise`  
  _protected_
- `String[] runConditions`  
  _protected_
- `float timeout`  
  _protected_
- `boolean useProjectedDistance`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `doubleValue()`
- **ctor** `doubleValue()`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **method** `ActionSet> getActionSets()`
- **method** `String[] getAttacks()`  
  _public_
- **method** `String> getAvailableActions()`
- **method** `CombatActionEvaluatorConfig.BasicAttacks getBasicAttacks()`  
  _public_
- **method** `String[] getCombatActions()`  
  _public_
- **method** `double[] getCooldownRange()`  
  _public_
- **method** `String> getInteractionVars(InteractionContext c)`
- **method** `double getMaxRange()`  
  _public_
- **method** `double getMaxRangeSquared()`  
  _public_
- **method** `double getMinActionUtility()`  
  _public_
- **method** `double getMinRunUtility()`  
  _public_
- **method** `double[] getPredictabilityRange()`  
  _public_
- **method** `String[] getRunConditions()`  
  _public_
- **method** `float getTimeout()`  
  _public_
- **method** `boolean isDamageFriendlies()`  
  _public_
- **method** `boolean isRandom()`  
  _public_
- **method** `boolean shouldUseProjectedDistance()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `ActionSet`

```java
static class ActionSet
```

#### Fields

- `CombatActionEvaluatorConfig.BasicAttacks basicAttacks`  
  _protected_
- `BuilderCodec<ActionSet> CODEC`  
  _final_
- `String[] combatActions`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `CombatActionEvaluatorConfig.BasicAttacks getBasicAttacks()`  
  _public_
- **method** `String[] getCombatActions()`  
  _public_
- **method** `String toString()`  
  _public_

### class `BasicAttacks`

```java
static class BasicAttacks
```

#### Fields

- `String[] attacks`  
  _protected_
- `BuilderCodec<BasicAttacks> CODEC`  
  _final_
- `double[] cooldownRange`  
  _protected_
- `boolean damageFriendlies`  
  _protected_
- `String> interactionVars`
- `double maxRange`  
  _protected_
- `double maxRangeSquared`  
  _protected_
- `boolean randomise`  
  _protected_
- `float timeout`  
  _protected_
- `boolean useProjectedDistance`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `doubleValue()`
- **ctor** `doubleValue()`
- **ctor** `emptyMap()`
- **method** `String[] getAttacks()`  
  _public_
- **method** `double[] getCooldownRange()`  
  _public_
- **method** `String> getInteractionVars(InteractionContext c)`
- **method** `double getMaxRange()`  
  _public_
- **method** `double getMaxRangeSquared()`  
  _public_
- **method** `float getTimeout()`  
  _public_
- **method** `boolean isDamageFriendlies()`  
  _public_
- **method** `boolean isRandom()`  
  _public_
- **method** `boolean shouldUseProjectedDistance()`  
  _public_
- **method** `String toString()`  
  _public_


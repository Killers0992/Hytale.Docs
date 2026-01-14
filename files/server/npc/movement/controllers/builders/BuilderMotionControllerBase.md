# server/npc/movement/controllers/builders/BuilderMotionControllerBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/controllers/builders/BuilderMotionControllerBase.java`

## Types

### class `BuilderMotionControllerBase`

```java
abstract class BuilderMotionControllerBase extends BuilderBaseWithType<MotionController> /* */
```

#### Fields

- `BuilderInfo builderInfo`
- `float epsilonAngle`  
  _protected_
- `double epsilonSpeed`  
  _protected_
- `DoubleHolder fastHorizontalThreshold`  
  _final_
- `double fastHorizontalThresholdRange`  
  _protected_
- `double forceVelocityDamping`  
  _protected_
- `FloatHolder maxHeadRotationSpeed`  
  _final_
- `DoubleHolder maxHorizontalSpeed`  
  _final_
- `boolean result`
- `return result`
- `return true`

#### Methods / Constructors

- **method** `new DoubleHolder()`
- **method** `new DoubleHolder()`
- **method** `new FloatHolder()`
- **method** `MotionController> getClassType()`
- **method** `float getEpsilonAngle()`  
  _public_
- **method** `double getEpsilonSpeed()`  
  _public_
- **method** `double getFastHorizontalThreshold(@Nonnull BuilderSupport builderSupport)`  
  _public_
- **method** `double getFastHorizontalThresholdRange()`  
  _public_
- **method** `double getForceVelocityDamping()`  
  _public_
- **method** `String getIdentifier()`  
  _public_
- **ctor** `getKeyName()`
- **method** `float getMaxHeadRotationSpeed(@Nonnull BuilderSupport support)`  
  _public_
- **method** `double getMaxHorizontalSpeed(@Nonnull BuilderSupport builderSupport)`  
  _public_
- **method** `boolean isEnabled(ExecutionContext context)`  
  _final_
- **method** `Builder<MotionController> readCommonConfig(@Nonnull JsonElement data)`  
  _public_
- **ctor** `readCommonConfig(data)`
- **ctor** `readTypeKey(data)`
- **ctor** `requireNonNull(builderInfo, "Have builder but can't get builderInfo for it")`
- **method** `boolean validate(String configName, @Nonnull NPCLoadTimeValidationHelper validationHelper, ExecutionContext context, Scope globalScope, @Nonnull List<String> errors)`  
  _public_
- **ctor** `validate(configName, validationHelper, context, globalScope, errors)`


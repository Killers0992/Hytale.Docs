# server/npc/corecomponents/entity/builders/BuilderSensorEntityBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/builders/BuilderSensorEntityBase.java`

## Types

### class `BuilderSensorEntityBase`

```java
abstract class BuilderSensorEntityBase extends BuilderSensorWithEntityFilters
```

#### Fields

- `BooleanHolder autoUnlockTarget`  
  _final_
- `BuilderValidationHelper builderHelper`
- `BuilderObjectReferenceHelper<ISensorEntityCollector> collector`  
  _final_
- `int i`
- `return i`
- `StringHolder ignoredTargetSlot`  
  _final_
- `StringHolder lockedTargetSlot`  
  _final_
- `BooleanHolder lockOnTarget`  
  _final_
- `DoubleHolder minRange`  
  _final_
- `BooleanHolder onlyLockedTarget`  
  _final_
- `BuilderObjectReferenceHelper<ISensorEntityPrioritiser> prioritiser`  
  _final_
- `DoubleHolder range`  
  _final_
- `String slot`
- `BooleanHolder useProjectedDistance`  
  _final_

#### Methods / Constructors

- **method** `new BooleanHolder()`
- **method** `new BooleanHolder()`
- **method** `new BooleanHolder()`
- **method** `new BooleanHolder()`
- **ctor** `build(support)`
- **ctor** `clearPrioritiserProvidedFilterTypes()`
- **ctor** `createFilterValidationHelper(ComponentContext.SensorEntity)`
- **method** `new DoubleHolder()`
- **method** `new DoubleHolder()`
- **ctor** `getBoolean(data, "LockOnTarget", this.lockOnTarget, false, BuilderDescriptorState.Stable, "Matched target becomes locked target", null)`
- **ctor** `getBoolean(data, "AutoUnlockTarget", this.autoUnlockTarget, false, BuilderDescriptorState.Stable, "Unlock locked target when sensor not matching it anymore", null)`
- **ctor** `getBoolean(data, "OnlyLockedTarget", this.onlyLockedTarget, false, BuilderDescriptorState.Stable, "Test only locked target", null)`
- **ctor** `getBoolean(data, "UseProjectedDistance", this.useProjectedDistance, false, BuilderDescriptorState.Stable, "Use the projected movement direction vector for distance, rather than the Euclidean distance", null)`
- **method** `ISensorEntityCollector getCollector(@Nonnull BuilderSupport support)`  
  _public_
- **method** `int getIgnoredTargetSlot(@Nonnull BuilderSupport support)`  
  _public_
- **method** `int getLockedTargetSlot(@Nonnull BuilderSupport support)`  
  _public_
- **method** `double getMinRange(@Nonnull BuilderSupport builderSupport)`  
  _public_
- **ctor** `getObject(data, "Prioritiser", this.prioritiser, BuilderDescriptorState.Stable, "A prioritiser for selecting results based on additional parameters", null, this.validationHelper)`
- **ctor** `getObject(data, "Collector", this.collector, BuilderDescriptorState.Stable, "A collector which can process all checked entities and act on them based on whether they match or not", null, this.validationHelper)`
- **method** `ISensorEntityPrioritiser getPrioritiser(@Nonnull BuilderSupport support)`  
  _public_
- **method** `double getRange(@Nonnull BuilderSupport builderSupport)`  
  _public_
- **ctor** `getTargetSlot(slot)`
- **method** `boolean isAutoUnlockTarget(@Nonnull BuilderSupport builderSupport)`  
  _public_
- **method** `boolean isLockOnTarget(@Nonnull BuilderSupport builderSupport)`  
  _public_
- **method** `boolean isOnlyLockedTarget(@Nonnull BuilderSupport builderSupport)`  
  _public_
- **method** `boolean isUseProjectedDistance(@Nonnull BuilderSupport support)`  
  _public_
- **ctor** `provideFeature(Feature.LiveEntity)`
- **method** `Builder<Sensor> readConfig(@Nonnull JsonElement data)`  
  _public_
- **method** `new SensorEntityPrioritiserDefault()`
- **method** `new StringHolder()`
- **method** `new StringHolder()`
- **method** `boolean validate(String configName, @Nonnull NPCLoadTimeValidationHelper validationHelper, @Nonnull ExecutionContext context, Scope globalScope, @Nonnull List<String> errors)`  
  _public_
- **ctor** `validate(configName, validationHelper, this.builderManager, context, globalScope, errors)`
- **ctor** `validateDoubleRelation(this.range, RelationalOperator.GreaterEqual, this.minRange)`


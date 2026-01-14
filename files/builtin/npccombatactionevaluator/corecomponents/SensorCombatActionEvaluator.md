# builtin/npccombatactionevaluator/corecomponents/SensorCombatActionEvaluator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/corecomponents/SensorCombatActionEvaluator.java`

## Types

### class `SensorCombatActionEvaluator`

```java
public class SensorCombatActionEvaluator extends SensorBase
```

#### Fields

- `double allowableDeviation`  
  _final_
- `CombatActionEvaluatorSystems.CombatConstructionData constructionData`
- `double distance`
- `return false`
- `return false`
- `Holder<EntityStore> holder`
- `double maxRange`
- `int maxRangeParameter`
- `SingleDoubleParameterProvider maxRangeParameterProvider`  
  _final_
- `int maxRangeStoreSlot`  
  _final_
- `double minRange`
- `int minRangeParameter`
- `SingleDoubleParameterProvider minRangeParameterProvider`  
  _final_
- `int minRangeStoreSlot`  
  _final_
- `MultipleParameterProvider parameterProvider`  
  _final_
- `double positioningAngle`
- `int positioningAngleParameter`
- `SingleDoubleParameterProvider positioningAngleParameterProvider`  
  _final_
- `int positioningAngleStoreSlot`  
  _final_
- `EntityPositionProvider positionProvider`  
  _final_
- `Vector3d selfPosition`
- `Ref<EntityStore> target`
- `boolean targetInRange`  
  _final_
- `Vector3d targetPosition`
- `int targetSlot`  
  _final_
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `ValueStore valueStore`
- `ValueStore> valueStoreComponentType`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `distanceTo(selfPosition)`
- **ctor** `getAllowableDeviation(support)`
- **ctor** `getComponent(ref, this.valueStoreComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getHolder()`
- **ctor** `getMarkedEntityRef(this.targetSlot)`
- **ctor** `getMaxRangeStoreSlot(support)`
- **ctor** `getMinRangeStoreSlot(support)`
- **ctor** `getParameterSlot("MinRange")`
- **ctor** `getParameterSlot("MaxRange")`
- **ctor** `getParameterSlot("PositioningAngle")`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPositioningAngleStoreSlot(support)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getTargetSlot(support)`
- **ctor** `if(target == null)`
- **ctor** `isTargetInRange(support)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `new MultipleParameterProvider()`
- **ctor** `overrideDouble(minRange)`
- **ctor** `overrideDouble(maxRange)`
- **ctor** `overrideDouble(positioningAngle)`
- **ctor** `readDouble(this.minRangeStoreSlot)`
- **ctor** `readDouble(this.maxRangeStoreSlot)`
- **ctor** `readDouble(this.positioningAngleStoreSlot)`
- **method** `public SensorCombatActionEvaluator(@Nonnull BuilderSensorCombatActionEvaluator builder, @Nonnull BuilderSupport support)`
- **ctor** `setMaxRangeSlot(this.maxRangeStoreSlot)`
- **ctor** `setMinRangeSlot(this.minRangeStoreSlot)`
- **ctor** `setPositioningAngleSlot(this.positioningAngleStoreSlot)`
- **method** `new SingleDoubleParameterProvider(minRangeParameter)`
- **method** `new SingleDoubleParameterProvider(maxRangeParameter)`
- **method** `new SingleDoubleParameterProvider(positioningAngleParameter)`


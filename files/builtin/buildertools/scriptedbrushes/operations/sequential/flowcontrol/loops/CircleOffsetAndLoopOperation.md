# builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/loops/CircleOffsetAndLoopOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/loops/CircleOffsetAndLoopOperation.java`

## Types

### class `CircleOffsetAndLoopOperation`

```java
public class CircleOffsetAndLoopOperation extends SequenceBrushOperation /* */
```

#### Fields

- `int circleRadius`
- `Integer circleRadiusArg`  
  _public_
- `BuilderCodec<CircleOffsetAndLoopOperation> CODEC`  
  _final_
- `boolean flipArg`  
  _public_
- `int i`
- `int IDLE_STATE`  
  _final_
- `String indexNameArg`  
  _public_
- `int MAX_REPETITIONS`  
  _final_
- `Integer numberOfCirclePointsArg`  
  _public_
- `int numPointsOnCircle`
- `< numPointsOnCircle`
- `List<Vector3i> offsetsInCircle`  
  _private_
- `Vector3i offsetVector`
- `Vector3i offsetWhenFirstReachedOperation`  
  _private_
- `Vector3i previousCircleOffset`  
  _private_
- `int repetitionsRemaining`  
  _private_
- `boolean rotateArg`  
  _public_
- `double theta`
- `double TWO_PI`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CircleOffsetAndLoopOperation()`
- **ctor** `clear()`
- **ctor** `clone()`
- **method** `int doubleToNearestInt(double number)`  
  _private_
- **ctor** `floor(number + 0.5D)`
- **ctor** `for(int i = 0; i < numPointsOnCircle; i++)`
- **ctor** `getOriginOffset()`
- **ctor** `if(this.rotateArg)`
- **ctor** `if(this.flipArg)`
- **ctor** `if(this.repetitionsRemaining == -1)`
- **ctor** `if(this.repetitionsRemaining == 0)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `loadOperatingIndex(this.indexNameArg, false)`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `void resetInternalState()`  
  _public_
- **ctor** `resetInternalState()`
- **ctor** `reversed()`
- **ctor** `setErrorFlag("Cannot have more than 100 repetitions")`
- **ctor** `setOriginOffset(this.offsetWhenFirstReachedOperation)`
- **ctor** `setOriginOffset(offsetVector)`
- **ctor** `super("Loop Previous And Set Offset In Circle", "Loops specified instructions and changes the offset after each loop in order to execute around a circle", false)`
- **ctor** `valueOf(3)`
- **ctor** `valueOf(5)`


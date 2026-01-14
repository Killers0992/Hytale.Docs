# builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/loops/CircleOffsetFromArgOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/loops/CircleOffsetFromArgOperation.java`

## Types

### class `CircleOffsetFromArgOperation`

```java
public class CircleOffsetFromArgOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderTool.ArgData argData`
- `BuilderTool builderTool`
- `int circleRadius`
- `String circleRadiusArg`  
  _public_
- `int circleRadiusArgVal`  
  _private_
- `Object circleRadiusArgValue`
- `BuilderCodec<CircleOffsetFromArgOperation> CODEC`  
  _final_
- `boolean flipArg`  
  _public_
- `int i`
- `int IDLE_STATE`  
  _final_
- `String indexNameArg`  
  _public_
- `ItemStack itemStack`
- `int MAX_REPETITIONS`  
  _final_
- `String numCirclePointsArg`  
  _public_
- `int numCirclePointsArgVal`  
  _private_
- `Object numCirclePointsArgValue`
- `int numPointsOnCircle`
- `< numPointsOnCircle`
- `List<Vector3i> offsetsInCircle`  
  _private_
- `Vector3i offsetVector`
- `Vector3i offsetWhenFirstReachedOperation`  
  _private_
- `Player playerComponent`
- `Vector3i previousCircleOffset`  
  _private_
- `int previousCirclePointsVal`  
  _private_
- `int previousCircleRadiusVal`  
  _private_
- `int repetitionsRemaining`  
  _private_
- `boolean rotateArg`  
  _public_
- `double theta`
- `Object> toolArgs`
- `double TWO_PI`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CircleOffsetFromArgOperation()`
- **ctor** `clear()`
- **ctor** `clone()`
- **method** `int doubleToNearestInt(double number)`  
  _private_
- **ctor** `floor(number + 0.5D)`
- **ctor** `for(int i = 0; i < numPointsOnCircle; i++)`
- **ctor** `get(this.numCirclePointsArg)`
- **ctor** `get(this.circleRadiusArg)`
- **ctor** `getActiveBuilderTool(playerComponent)`
- **ctor** `getItemArgData(itemStack)`
- **ctor** `getItemInHand()`
- **ctor** `getOriginOffset()`
- **ctor** `if(this.rotateArg)`
- **ctor** `if(this.flipArg)`
- **ctor** `if(this.repetitionsRemaining == -1)`
- **ctor** `if(builderTool == null)`
- **ctor** `if(itemStack == null)`
- **ctor** `if(this.numCirclePointsArgVal > 100)`
- **ctor** `if(this.repetitionsRemaining == 0)`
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
- **ctor** `setErrorFlag("CircleOffsetFromArg: No active builder tool")`
- **ctor** `setErrorFlag("CircleOffsetFromArg: No item in hand")`
- **ctor** `setErrorFlag("CircleOffsetFromArg: Tool arg '" + this.numCirclePointsArg + "' not found")`
- **ctor** `setErrorFlag("CircleOffsetFromArg: Tool arg '" + this.numCirclePointsArg + "' not found")`
- **ctor** `setErrorFlag("Cannot have more than 100 repetitions")`
- **ctor** `setOriginOffset(this.offsetWhenFirstReachedOperation)`
- **ctor** `setOriginOffset(offsetVector)`
- **ctor** `super("Loop Previous And Set Offset In Circle", "Loops specified instructions and changes the offset after each loop in order to execute around a circle", false)`
- **ctor** `tool()`


# server/npc/asset/builder/validators/TemporalSequenceValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/TemporalSequenceValidator.java`

## Types

### class `TemporalSequenceValidator`

```java
public class TemporalSequenceValidator extends TemporalArrayValidator /* */
```

#### Fields

- `LocalDateTime dateValue`
- `boolean expectPeriod`
- `return false`
- `return false`
- `return false`
- `return false`
- `int i`
- `TemporalAmount lower`  
  _final_
- `LocalDateTime max`
- `LocalDateTime min`
- `LocalDateTime previousValue`
- `RelationalOperator relationLower`  
  _final_
- `RelationalOperator relationSequence`  
  _final_
- `RelationalOperator relationUpper`  
  _final_
- `return true`
- `TemporalAmount upper`  
  _final_
- `TemporalAmount value`
- `LocalDateTime zeroDate`

#### Methods / Constructors

- **method** `TemporalSequenceValidator betweenMonotonic(TemporalAmount lower, TemporalAmount upper)`  
  _static_
- **method** `TemporalSequenceValidator betweenWeaklyMonotonic(TemporalAmount lower, TemporalAmount upper)`  
  _static_
- **method** `boolean compare(@Nonnull LocalDateTime value, @Nonnull RelationalOperator op, LocalDateTime c)`  
  _static_
- **ctor** `equals(c)`
- **ctor** `equals(c)`
- **method** `String errorMessage(String name, TemporalAmount[] value)`  
  _public_
- **ctor** `for(int i = 0; i < values.length; i++)`
- **ctor** `if(i > 0 && this.relationSequence != null)`
- **ctor** `isAfter(c)`
- **ctor** `isBefore(c)`
- **method** `new MatchException(null, null)`
- **ctor** `ofInstant(WorldTimeResource.ZERO_YEAR, WorldTimeResource.ZONE_OFFSET)`
- **ctor** `plus(this.lower)`
- **ctor** `plus(this.upper)`
- **ctor** `plus(values[i])`
- **ctor** `plus(values[i - 1])`
- **ctor** `switch(op)`
- **method** `private TemporalSequenceValidator(RelationalOperator relationLower, TemporalAmount lower, RelationalOperator relationUpper, TemporalAmount upper, RelationalOperator relationSequence)`
- **method** `new TemporalSequenceValidator(RelationalOperator.GreaterEqual, lower, RelationalOperator.LessEqual, upper, RelationalOperator.Less)`
- **method** `new TemporalSequenceValidator(RelationalOperator.GreaterEqual, lower, RelationalOperator.LessEqual, upper, RelationalOperator.LessEqual)`
- **method** `boolean test(@Nonnull TemporalAmount[] values)`  
  _public_


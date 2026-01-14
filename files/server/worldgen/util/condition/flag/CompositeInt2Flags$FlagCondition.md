# server/worldgen/util/condition/flag/CompositeInt2Flags$FlagCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/condition/flag/CompositeInt2Flags$FlagCondition.java`

## Types

### class `FlagCondition`

```java
public class FlagCondition implements IntBinaryOperator /* */
```

#### Fields

- `IIntCondition condition`  
  _final_
- `int flags`  
  _final_
- `FlagOperator operator`  
  _final_
- `return output`

#### Methods / Constructors

- **ctor** `apply(output, this.flags)`
- **method** `int applyAsInt(int input, int output)`  
  _public_
- **method** `int eval(int input, int output)`  
  _public_
- **method** `return eval(input, output)`
- **method** `public FlagCondition(IIntCondition condition, FlagOperator operator, int flags)`
- **method** `String toString()`  
  _public_


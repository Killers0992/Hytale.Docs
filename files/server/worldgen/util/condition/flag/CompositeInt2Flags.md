# server/worldgen/util/condition/flag/CompositeInt2Flags.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/condition/flag/CompositeInt2Flags.java`

## Types

### class `CompositeInt2Flags`

```java
public class CompositeInt2Flags implements Int2FlagsCondition
```

#### Fields

- `IIntCondition condition`  
  _final_
- `int defaultResult`  
  _final_
- `FlagCondition[] flags`  
  _final_
- `int flags`  
  _final_
- `FlagOperator operator`  
  _final_
- `int output`
- `return output`
- `return output`

#### Methods / Constructors

- **ctor** `apply(output, this.flags)`
- **method** `int applyAsInt(int input, int output)`  
  _public_
- **method** `public CompositeInt2Flags(int defaultResult, FlagCondition[] flags)`
- **method** `int eval(int input)`  
  _public_
- **ctor** `eval(input, output)`
- **method** `int eval(int input, int output)`  
  _public_
- **method** `return eval(input, output)`
- **method** `public FlagCondition(IIntCondition condition, FlagOperator operator, int flags)`
- **ctor** `for(FlagCondition flag : this.flags)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `FlagCondition`

```java
static class FlagCondition implements IntBinaryOperator /* */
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


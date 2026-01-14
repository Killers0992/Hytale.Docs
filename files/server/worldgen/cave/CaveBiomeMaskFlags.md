# server/worldgen/cave/CaveBiomeMaskFlags.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/CaveBiomeMaskFlags.java`

## Types

### class `CaveBiomeMaskFlags`

```java
public class CaveBiomeMaskFlags
```

#### Fields

- `int ALLOW_ALL`  
  _final_
- `int CONTINUE`  
  _final_
- `Int2FlagsCondition DEFAULT_ALLOW`  
  _final_
- `Int2FlagsCondition DEFAULT_DENY`  
  _final_
- `int DEFAULT_RESULT`  
  _final_
- `int DISALLOW_ALL`  
  _final_
- `int GENERATE`  
  _final_
- `int POPULATE`  
  _final_

#### Methods / Constructors

- **method** `boolean canContinue(int value)`  
  _static_
- **method** `boolean canGenerate(int value)`  
  _static_
- **method** `boolean canPopulate(int value)`  
  _static_
- **method** `new ConstantInt2Flags(7)`
- **method** `new ConstantInt2Flags(0)`
- **method** `return test(value, 1)`
- **method** `return test(value, 2)`
- **method** `return test(value, 4)`
- **method** `boolean test(int value, int flag)`  
  _static_

### class `Defaults`

```java
static class Defaults
```

#### Fields

- `int ALLOW_ALL`  
  _final_
- `int DEFAULT_RESULT`  
  _final_
- `int DISALLOW_ALL`  
  _final_


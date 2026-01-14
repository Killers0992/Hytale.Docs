# server/npc/asset/builder/validators/IntValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/IntValidator.java`

## Types

### class `IntValidator`

```java
abstract class IntValidator extends Validator /* */
```

#### Methods / Constructors

- **method** `boolean compare(int value, @Nonnull RelationalOperator op, int c)`  
  _static_
- **method** `String errorMessage(int paramInt)`  
  _abstract_
- **method** `String errorMessage(int paramInt, String paramString)`  
  _abstract_
- **method** `new MatchException(null, null)`
- **ctor** `return(value < c)`
- **ctor** `return(value <= c)`
- **ctor** `return(value > c)`
- **ctor** `return(value >= c)`
- **ctor** `return(value == c)`
- **ctor** `switch(op)`
- **method** `boolean test(int paramInt)`  
  _abstract_


# server/npc/asset/builder/validators/DoubleValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/DoubleValidator.java`

## Types

### class `DoubleValidator`

```java
abstract class DoubleValidator extends Validator /* */
```

#### Methods / Constructors

- **method** `boolean compare(double value, @Nonnull RelationalOperator predicate, double c)`  
  _static_
- **method** `String errorMessage(double paramDouble)`  
  _abstract_
- **method** `String errorMessage(double paramDouble, String paramString)`  
  _abstract_
- **method** `new MatchException(null, null)`
- **ctor** `return(value < c)`
- **ctor** `return(value <= c)`
- **ctor** `return(value > c)`
- **ctor** `return(value >= c)`
- **ctor** `return(value == c)`
- **ctor** `switch(predicate)`
- **method** `boolean test(double paramDouble)`  
  _abstract_


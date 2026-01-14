# server/npc/asset/builder/expression/BuilderExpressionStaticNumber.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/expression/BuilderExpressionStaticNumber.java`

## Types

### class `BuilderExpressionStaticNumber`

```java
public class BuilderExpressionStaticNumber extends BuilderExpression /* */
```

#### Fields

- `double number`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `void addToScope(String name, @Nonnull StdScope scope)`  
  _public_
- **ctor** `addVar(name, this.number)`
- **method** `public BuilderExpressionStaticNumber(double number)`
- **ctor** `changeValue(name, this.number)`
- **method** `double getNumber(ExecutionContext executionContext)`  
  _public_
- **method** `ValueType getType()`  
  _public_
- **method** `boolean isStatic()`  
  _public_
- **method** `void updateScope(@Nonnull StdScope scope, String name, ExecutionContext executionContext)`  
  _public_


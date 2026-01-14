# server/npc/asset/builder/expression/BuilderExpressionStaticBoolean.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/expression/BuilderExpressionStaticBoolean.java`

## Types

### class `BuilderExpressionStaticBoolean`

```java
public class BuilderExpressionStaticBoolean extends BuilderExpression /* */
```

#### Fields

- `boolean bool`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `void addToScope(String name, @Nonnull StdScope scope)`  
  _public_
- **ctor** `addVar(name, this.bool)`
- **method** `public BuilderExpressionStaticBoolean(boolean bool)`
- **ctor** `changeValue(name, this.bool)`
- **method** `boolean getBoolean(ExecutionContext executionContext)`  
  _public_
- **method** `ValueType getType()`  
  _public_
- **method** `boolean isStatic()`  
  _public_
- **method** `void updateScope(@Nonnull StdScope scope, String name, ExecutionContext executionContext)`  
  _public_


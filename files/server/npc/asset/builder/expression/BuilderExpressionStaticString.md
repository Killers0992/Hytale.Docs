# server/npc/asset/builder/expression/BuilderExpressionStaticString.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/expression/BuilderExpressionStaticString.java`

## Types

### class `BuilderExpressionStaticString`

```java
public class BuilderExpressionStaticString extends BuilderExpression /* */
```

#### Fields

- `String string`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `void addToScope(String name, @Nonnull StdScope scope)`  
  _public_
- **ctor** `addVar(name, this.string)`
- **method** `public BuilderExpressionStaticString(String string)`
- **ctor** `changeValue(name, this.string)`
- **method** `String getString(ExecutionContext executionContext)`  
  _public_
- **method** `ValueType getType()`  
  _public_
- **method** `boolean isStatic()`  
  _public_
- **method** `void updateScope(@Nonnull StdScope scope, String name, ExecutionContext executionContext)`  
  _public_


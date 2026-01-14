# server/npc/asset/builder/BuilderModifier$ExpressionHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderModifier$ExpressionHolder.java`

## Types

### class `ExpressionHolder`

```java
class ExpressionHolder
```

#### Fields

- `BuilderExpression expression`  
  _final_
- `BuilderExpression> interfaceMappedExpressions`

#### Methods / Constructors

- **method** `void addInterfaceMappedExpression(String interfaceKey, BuilderExpression expression)`  
  _public_
- **method** `public ExpressionHolder()`
- **method** `public ExpressionHolder(BuilderExpression expression)`
- **ctor** `get(interfaceKey)`
- **method** `BuilderExpression getExpression(@Nullable String interfaceKey)`  
  _public_
- **method** `boolean hasInterfaceMappedExpression(String interfaceKey)`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `put(interfaceKey, expression)`
- **ctor** `this(null)`


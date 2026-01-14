# server/npc/util/expression/compile/ast/ASTOperand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/ast/ASTOperand.java`

## Types

### class `ASTOperand`

```java
abstract class ASTOperand extends AST /* */
```

#### Fields

- `Scope scope`
- `Token token`
- `int tokenPosition`
- `String tokenString`

#### Methods / Constructors

- **method** `public ASTOperand(@Nonnull ValueType valueType, @Nonnull Token token, int tokenPosition)`
- **method** `new ASTOperandNumber(token, tokenPosition, operand.tokenNumber)`
- **method** `new ASTOperandString(token, tokenPosition, tokenString)`
- **method** `ASTOperand createFromOperand(@Nonnull Token token, int tokenPosition, @Nonnull ExecutionContext.Operand operand)`  
  _static_
- **method** `ASTOperand createFromParsedToken(@Nonnull Parser.ParsedToken operand, @Nonnull CompileContext compileContext)`  
  _static_
- **method** `return createFromScopeConstant(token, tokenPosition, scope, tokenString)`
- **method** `ASTOperand createFromScopeConstant(@Nonnull Token token, int tokenPosition, @Nonnull Scope scope, String identifier)`  
  _static_
- **ctor** `getScope()`
- **ctor** `super(valueType, token, tokenPosition)`
- **ctor** `switch(token)`


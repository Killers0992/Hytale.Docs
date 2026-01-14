# server/npc/util/expression/compile/ast/ASTOperator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/ast/ASTOperator.java`

## Types

### class `ASTOperator`

```java
abstract class ASTOperator extends AST /* */
```

#### Fields

- `List<AST> arguments`  
  _final_

#### Methods / Constructors

- **ctor** `add(argument)`
- **method** `void addArgument(@Nonnull AST argument)`  
  _public_
- **method** `public ASTOperator(@Nonnull ValueType returnType, @Nonnull Token token, int tokenPosition)`
- **ctor** `catch(NoSuchElementException e)`
- **ctor** `fromBinaryOperator(operand, compileContext)`
- **method** `void fromParsedOperator(@Nonnull Parser.ParsedToken operand, @Nonnull CompileContext compileContext)`  
  _static_
- **ctor** `fromUnaryOperator(operand, compileContext)`
- **method** `ValueType genCode(@Nonnull List<ExecutionContext.Instruction> list, Scope scope)`  
  _public_
- **ctor** `genCode(list, scope)`
- **method** `List<AST> getArguments()`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `new ParseException("Not enough operands for operator '" + operand.tokenString, operand.tokenPosition)`
- **ctor** `setParent(this)`
- **ctor** `super(returnType, token, tokenPosition)`


# server/npc/util/expression/compile/ast/ASTOperatorUnary.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/ast/ASTOperatorUnary.java`

## Types

### class `ASTOperatorUnary`

```java
public class ASTOperatorUnary extends ASTOperator /* */
```

#### Fields

- `ExecutionContext executionContext`
- `return false`
- `List<ExecutionContext.Instruction> instructionList`
- `AST node`
- `Stack<AST> operandStack`
- `OperatorUnary operatorUnary`
- `ValueType ret`
- `Token token`
- `int tokenPosition`

#### Methods / Constructors

- **ctor** `addArgument(argument)`
- **method** `public ASTOperatorUnary(@Nonnull OperatorUnary operatorUnary, @Nonnull Token token, int tokenPosition, @Nonnull AST argument)`
- **ctor** `catch(NoSuchElementException e)`
- **ctor** `clear()`
- **ctor** `execute(instructionList)`
- **method** `void fromUnaryOperator(@Nonnull Parser.ParsedToken operand, @Nonnull CompileContext compileContext)`  
  _static_
- **ctor** `genCode(instructionList, null)`
- **ctor** `getCodeGen()`
- **ctor** `getExecutionContext()`
- **ctor** `getInstructions()`
- **ctor** `getOperandStack()`
- **ctor** `if(operatorUnary == null)`
- **ctor** `if(ret == ValueType.VOID)`
- **method** `new IllegalStateException("Failed to evaluate constant unary AST")`
- **method** `boolean isConstant()`  
  _public_
- **method** `new ParseException("Not enough operands for operator '" + operand.tokenString, tokenPosition)`
- **ctor** `pop()`
- **ctor** `push(node)`


# server/npc/util/expression/compile/ast/ASTOperatorFunctionCall.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/ast/ASTOperatorFunctionCall.java`

## Types

### class `ASTOperatorFunctionCall`

```java
public class ASTOperatorFunctionCall extends ASTOperator /* */
```

#### Fields

- `AST ast`
- `ExecutionContext executionContext`
- `return false`
- `int firstArgument`
- `ASTOperatorFunctionCall function`
- `String functionName`  
  _final_
- `String functionName`
- `AST functionNameAST`
- `int i`
- `ASTOperandIdentifier identifier`
- `List<ExecutionContext.Instruction> instructionList`
- `boolean isConstant`
- `int j`
- `int k`
- `int len`
- `< len`
- `< len`
- `< len`
- `StringBuilder name`
- `Stack<AST> operandStack`
- `ValueType resultType`
- `ValueType ret`
- `Scope scope`

#### Methods / Constructors

- **ctor** `append('@')`
- **method** `public ASTOperatorFunctionCall(@Nonnull ValueType returnType, String functionName, int tokenPosition)`
- **ctor** `clear()`
- **ctor** `execute(instructionList, scope)`
- **ctor** `for(int i = firstArgument; i < len; i++)`
- **ctor** `for(int k = firstArgument; k < len; k++)`
- **ctor** `for(int j = firstArgument; j < len; j++)`
- **method** `void fromParsedFunction(int argumentCount, @Nonnull CompileContext compileContext)`  
  _static_
- **ctor** `genCode(instructionList, null)`
- **ctor** `get(len - argumentCount - 1)`
- **ctor** `get(i)`
- **ctor** `getExecutionContext()`
- **ctor** `getInstructions()`
- **ctor** `getOperandStack()`
- **ctor** `getScope()`
- **ctor** `getType(functionName)`
- **ctor** `if(functionNameAST instanceof ASTOperandIdentifier)`
- **ctor** `if(resultType == null)`
- **ctor** `if(isConstant)`
- **ctor** `if(ret == ValueType.VOID)`
- **method** `new IllegalStateException("Failed to evaluate constant function AST")`
- **method** `boolean isConstant()`  
  _public_
- **ctor** `isConstant()`
- **ctor** `isConstant(functionName)`
- **ctor** `push(function)`
- **ctor** `setSize(firstArgument - 1)`
- **ctor** `setSize(firstArgument - 1)`
- **ctor** `size()`
- **ctor** `super(returnType, Token.FUNCTION_CALL, tokenPosition)`
- **ctor** `toString()`


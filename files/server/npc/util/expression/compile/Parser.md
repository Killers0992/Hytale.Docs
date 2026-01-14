# server/npc/util/expression/compile/Parser.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/Parser.java`

## Types

### class `Parser`

```java
public class Parser
```

#### Fields

- `ParsedToken bracket`
- `Deque<ParsedToken> bracketStack`  
  _private_
- `LexerContext<Token> context`  
  _private_
- `int deltaArity`
- `String EXPECTED_BINARY_OPERATOR`  
  _final_
- `String EXPECTED_UNARY_OPERATOR`  
  _final_
- `return false`
- `ParsedToken first`
- `ParsedToken first`
- `String ILLEGAL_USE_OF_ARGUMENT_LIST`  
  _final_
- `boolean isFunctionCall`  
  _public_
- `boolean isTuple`  
  _public_
- `Token lastToken`
- `Lexer<Token> lexer`  
  _private_
- `String MISMATCHED_CLOSING_BRACKET`  
  _final_
- `String MISSING_CLOSING_BRACKET`  
  _final_
- `boolean mustBeUnary`
- `String NOT_ENOUGH_OPERANDS`  
  _final_
- `int operandCount`  
  _public_
- `Deque<ParsedToken> operatorStack`  
  _private_
- `Token otherBracket`
- `ParsedToken parsedToken`
- `throws ParseException`
- `throws ParseException`
- `int requiredOperands`
- `ParsedToken stackToken`
- `int stackTokenPrecedence`
- `Token token`  
  _public_
- `Token token`
- `double tokenNumber`  
  _public_
- `int tokenPosition`  
  _public_
- `int tokenPrecedence`
- `String tokenString`  
  _public_
- `String TOO_MANY_OPERANDS`  
  _final_
- `int tupleLength`  
  _public_

#### Methods / Constructors

- **ctor** `adjustOperandCount(first, bracket.operandCount)`
- **ctor** `adjustOperandCount(first, bracket.operandCount)`
- **ctor** `adjustOperandCount(stackToken, bracket.operandCount)`
- **ctor** `adjustOperandCount(parsedToken, bracket.operandCount)`
- **method** `int adjustOperandCount(@Nonnull ParsedToken parsedToken, int operandCount)`  
  _private_
- **ctor** `arity(parsedToken.token)`
- **method** `int arity(@Nonnull Token operator)`  
  _private_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `done()`
- **method** `void done()`
- **method** `ParsedToken fromLexer(@Nonnull Lexer<Token> lexer, @Nonnull LexerContext<Token> context)`  
  _static_
- **ctor** `fromLexer(this.lexer, this.context)`
- **ctor** `getMatchingBracket()`
- **ctor** `getPrecedence()`
- **ctor** `getPrecedence()`
- **ctor** `getTokenNumber()`
- **ctor** `getTokenPosition()`
- **ctor** `getTokenString()`
- **ctor** `getUnaryVariant()`
- **method** `boolean hasLowerPrecedence(@Nonnull Token token, @Nullable ParsedToken stackToken)`  
  _private_
- **ctor** `if(token == Token.OPEN_BRACKET)`
- **ctor** `if(lastToken == Token.IDENTIFIER)`
- **ctor** `if(bracket.token != otherBracket)`
- **ctor** `if(bracket.isFunctionCall)`
- **method** `else if(bracket.isTuple)`
- **ctor** `if(!bracket.isTuple)`
- **ctor** `if(bracket.token != Token.END)`
- **ctor** `if(bracket.isTuple && bracket.tupleLength == 0 && bracket.operandCount == 0)`
- **ctor** `if(bracket.operandCount <= 0)`
- **ctor** `if(bracket.operandCount > 1)`
- **ctor** `if(operandCount < requiredOperands)`
- **ctor** `init(expression)`
- **ctor** `nextToken(context)`
- **method** `ParsedToken nextToken()`  
  _private_
- **ctor** `nextToken()`
- **ctor** `nextToken()`
- **method** `void parse(@Nonnull String expression, @Nonnull ParsedTokenConsumer tokenConsumer)`  
  _public_
- **method** `public ParsedToken(@Nonnull LexerContext<Token> context)`
- **method** `public ParsedToken(Token token)`
- **method** `new ParsedToken(context)`
- **method** `new ParseException("Mismatched closing bracket", parsedToken.tokenPosition)`
- **method** `new ParseException("Illegal use of argument list", parsedToken.tokenPosition)`
- **method** `new ParseException("Expected unary operator", parsedToken.tokenPosition)`
- **method** `new ParseException("Expected binary operator", parsedToken.tokenPosition)`
- **method** `new ParseException("Missing closing bracket", bracket.tokenPosition)`
- **method** `new ParseException("Not enough operands", 0)`
- **method** `new ParseException("Too many operands", 0)`
- **method** `new ParseException("Not enough operands", parsedToken.tokenPosition)`
- **method** `public Parser(Lexer<Token> lexer)`
- **ctor** `peek()`
- **ctor** `peek()`
- **ctor** `peek()`
- **ctor** `peek()`
- **ctor** `peekOperator()`
- **ctor** `peekOperator()`
- **ctor** `peekOperator()`
- **ctor** `peekOperator()`
- **method** `ParsedToken peekOperator()`  
  _public_
- **ctor** `pop()`
- **ctor** `pop()`
- **ctor** `pop()`
- **ctor** `pop()`
- **ctor** `pop()`
- **ctor** `pop()`
- **ctor** `processFunction(bracket.tupleLength)`
- **method** `void processFunction(int param1Int)`
- **ctor** `processOperator(first)`
- **ctor** `processOperator(first)`
- **ctor** `processOperator(stackToken)`
- **ctor** `processOperator(parsedToken)`
- **method** `void processOperator(Parser.ParsedToken param1ParsedToken)`
- **ctor** `processTuple(bracket, bracket.tupleLength)`
- **method** `void processTuple(Parser.ParsedToken param1ParsedToken, int param1Int)`
- **ctor** `push(parsedToken)`
- **ctor** `push(parsedToken)`
- **ctor** `push(parsedToken)`
- **ctor** `pushOperand(parsedToken)`
- **method** `void pushOperand(Parser.ParsedToken param1ParsedToken)`
- **method** `new RuntimeException("Arity only possible with operators")`
- **ctor** `validateOperandCount(bracket)`
- **ctor** `validateOperandCount(bracket)`
- **ctor** `validateOperandCount(bracket)`
- **method** `void validateOperandCount(@Nonnull ParsedToken bracket)`  
  _private_

### class `ParsedToken`

```java
static class ParsedToken
```

#### Fields

- `boolean isFunctionCall`  
  _public_
- `boolean isTuple`  
  _public_
- `int operandCount`  
  _public_
- `Token token`  
  _public_
- `double tokenNumber`  
  _public_
- `int tokenPosition`  
  _public_
- `String tokenString`  
  _public_
- `int tupleLength`  
  _public_

#### Methods / Constructors

- **method** `ParsedToken fromLexer(@Nonnull Lexer<Token> lexer, @Nonnull LexerContext<Token> context)`  
  _static_
- **ctor** `getTokenNumber()`
- **ctor** `getTokenPosition()`
- **ctor** `getTokenString()`
- **ctor** `nextToken(context)`
- **method** `public ParsedToken(@Nonnull LexerContext<Token> context)`
- **method** `public ParsedToken(Token token)`
- **method** `new ParsedToken(context)`

### interface `ParsedTokenConsumer`

```java
static interface ParsedTokenConsumer
```

#### Fields

- `throws ParseException`
- `throws ParseException`

#### Methods / Constructors

- **method** `void done()`
- **method** `void processFunction(int param1Int)`
- **method** `void processOperator(Parser.ParsedToken param1ParsedToken)`
- **method** `void processTuple(Parser.ParsedToken param1ParsedToken, int param1Int)`
- **method** `void pushOperand(Parser.ParsedToken param1ParsedToken)`


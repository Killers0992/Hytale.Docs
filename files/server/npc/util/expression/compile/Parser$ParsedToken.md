# server/npc/util/expression/compile/Parser$ParsedToken.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/Parser$ParsedToken.java`

## Types

### class `ParsedToken`

```java
public class ParsedToken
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


# server/npc/util/expression/compile/LexerContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/LexerContext.java`

## Types

### class `LexerContext`

```java
public class LexerContext
```

#### Fields

- `char ch`
- `return ch`
- `char ch`
- `String expression`  
  _private_
- `int length`  
  _private_
- `int position`  
  _private_
- `Token token`  
  _private_
- `return token`
- `double tokenNumber`  
  _private_
- `int tokenPosition`  
  _private_
- `StringBuilder tokenString`  
  _private_

#### Methods / Constructors

- **method** `char addTokenCharacter(char ch)`  
  _protected_
- **method** `void adjustPosition(int newPosition)`  
  _protected_
- **ctor** `append(ch)`
- **ctor** `append(ch)`
- **ctor** `append(ch)`
- **ctor** `append(ch)`
- **ctor** `append(ch)`
- **ctor** `append(firstLetter)`
- **ctor** `charAt(this.position)`
- **ctor** `charAt(this.position)`
- **ctor** `copyDigits(ch)`
- **ctor** `copyDigits(ch)`
- **ctor** `copyDigits(ch)`
- **method** `char copyDigits(char ch)`  
  _private_
- **method** `char currentChar()`  
  _protected_
- **ctor** `currentChar()`
- **method** `boolean eatWhiteSpace()`  
  _protected_
- **method** `String getExpression()`  
  _public_
- **method** `int getPosition()`  
  _protected_
- **method** `Token getToken()`  
  _public_
- **method** `double getTokenNumber()`  
  _public_
- **method** `int getTokenPosition()`  
  _public_
- **method** `String getTokenString()`  
  _public_
- **method** `boolean haveChar()`  
  _protected_
- **ctor** `if(this.position >= this.length)`
- **ctor** `if(newPosition < this.position)`
- **ctor** `if(this.position < this.length && ch == '.')`
- **ctor** `if(ch == '-' || ch == '+')`
- **method** `void init(@Nonnull String expression)`  
  _public_
- **method** `boolean isNumber(char firstLetter)`  
  _protected_
- **ctor** `length()`
- **method** `char nextChar(String error)`  
  _protected_
- **ctor** `nextChar("Invalid number format")`
- **ctor** `nextChar("Invalid number format")`
- **ctor** `nextChar("Unterminated string")`
- **ctor** `nextChar("Unterminated string")`
- **method** `new ParseException(error, this.tokenPosition)`
- **method** `new ParseException("Invalid number format", this.tokenPosition)`
- **method** `new ParseException("Invalid number format", this.tokenPosition)`
- **method** `void parseIdent(char firstLetter)`  
  _protected_
- **method** `void parseNumber(char firstChar)`  
  _protected_
- **method** `void parseString(char delimiter)`  
  _protected_
- **method** `char peekChar(char defaultChar)`  
  _protected_
- **method** `char peekChar()`  
  _protected_
- **method** `char peekChar(int lookahead, char defaultChar)`  
  _protected_
- **method** `char peekChar(int lookahead)`  
  _protected_
- **method** `return peekChar()`
- **method** `void resetToken()`  
  _public_
- **ctor** `return(this.position < this.length)`
- **ctor** `return(this.position < this.length)`
- **ctor** `setLength(0)`
- **method** `void setPosition(int position)`  
  _protected_
- **method** `Token setToken(Token token)`  
  _public_
- **method** `new StringBuilder(200)`
- **ctor** `toString()`
- **ctor** `while(this.position < this.length)`
- **ctor** `while(ch != delimiter)`


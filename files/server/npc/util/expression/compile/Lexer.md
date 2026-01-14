# server/npc/util/expression/compile/Lexer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/Lexer.java`

## Types

### class `Lexer`

```java
public class Lexer extends Supplier<String>> /* */
```

#### Fields

- `char ch`
- `char ch`
- `CharacterSequenceMatcher<Token> characterSequenceMatcher`  
  _final_
- `CharacterSequenceMatcher<Token> characterSequenceMatcher`
- `return characterSequenceMatcher`
- `CharacterSequenceMatcher<Token> child`
- `List<CharacterSequenceMatcher<Token>> children`  
  _public_
- `int index`
- `int index`
- `String INVALID_CHARACTER_IN_EXPRESSION`  
  _final_
- `String INVALID_NUMBER_FORMAT`  
  _final_
- `CharacterSequenceMatcher<Token> lastTerminal`
- `int lastValidPosition`
- `char letter`  
  _public_
- `char letter`
- `CharacterSequenceMatcher<Token> lookup`
- `CharacterSequenceMatcher<Token> lookup`
- `CharacterSequenceMatcher<Token> matcher`
- `return null`
- `return null`
- `int size`
- `int size`
- `Token token`  
  _public_
- `Token tokenEnd`  
  _final_
- `Token tokenIdent`  
  _final_
- `Token tokenNumber`  
  _final_
- `Token tokenString`  
  _final_
- `String UNTERMINATED_STRING`  
  _final_

#### Methods / Constructors

- **ctor** `add(index, lookup)`
- **ctor** `add(lookup)`
- **ctor** `addTail(token, depth, text, maxDepth, lookup)`
- **ctor** `addTail(token, depth, text, maxDepth, lookup)`
- **method** `void addTail(Token token, int depth, @Nonnull String text, int maxDepth, @Nonnull CharacterSequenceMatcher<Token> lookup)`  
  _private_
- **method** `void addToken(Token token, int depth, @Nonnull String text, int maxDepth)`  
  _protected_
- **ctor** `addToken(token, depth + 1, text, maxDepth)`
- **method** `void addToken(Token token, @Nonnull String text)`  
  _protected_
- **ctor** `addToken(token, depth + 1, text, maxDepth)`
- **ctor** `addTokenCharacter(ch)`
- **ctor** `adjustPosition(lastValidPosition + 1)`
- **ctor** `append(token, depth, text, maxDepth, ch)`
- **ctor** `append(token, depth, text, maxDepth, ch)`
- **method** `void append(Token token, int depth, @Nonnull String text, int maxDepth, char ch)`  
  _private_
- **method** `public CharacterSequenceMatcher()`
- **method** `public CharacterSequenceMatcher(char letter)`
- **method** `new CharacterSequenceMatcher(ch)`
- **method** `new CharacterSequenceMatcher(ch)`
- **ctor** `charAt(depth)`
- **ctor** `currentChar()`
- **ctor** `get(index)`
- **ctor** `get(index)`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `if(this.children == null)`
- **ctor** `if(index == size)`
- **ctor** `if(child.letter == ch)`
- **ctor** `if(depth == maxDepth)`
- **ctor** `if(child.token != null)`
- **ctor** `if(depth == maxDepth)`
- **ctor** `if(this.children != null)`
- **ctor** `if(letter > ch)`
- **ctor** `if(ch == '"' || ch == '\'')`
- **ctor** `if(matcher.token != null)`
- **ctor** `if(lastTerminal != null)`
- **method** `public Lexer(Token tokenEnd, Token tokenIdent, Token tokenString, Token tokenNumber, @Nonnull Stream<Token> operators)`
- **method** `CharacterSequenceMatcher<Token> matchLetter(char ch)`  
  _protected_
- **ctor** `matchLetter(ch)`
- **ctor** `matchLetter(ch)`
- **method** `Token nextToken(@Nonnull LexerContext<Token> context)`  
  _public_
- **method** `new ObjectArrayList()`
- **ctor** `parseIdent(ch)`
- **ctor** `parseNumber(ch)`
- **ctor** `parseString(ch)`
- **ctor** `resetToken()`
- **method** `new RuntimeException("Duplicate operator " + text)`
- **ctor** `setToken(this.tokenEnd)`
- **ctor** `setToken(this.tokenIdent)`
- **ctor** `setToken(this.tokenNumber)`
- **ctor** `setToken(this.tokenString)`
- **ctor** `setToken(lastTerminal.token)`
- **ctor** `size()`
- **ctor** `size()`
- **ctor** `while(index < size)`
- **ctor** `while(matcher != null)`

### class `CharacterSequenceMatcher`

```java
static class CharacterSequenceMatcher
```

#### Fields

- `char ch`
- `CharacterSequenceMatcher<Token> characterSequenceMatcher`
- `return characterSequenceMatcher`
- `CharacterSequenceMatcher<Token> child`
- `List<CharacterSequenceMatcher<Token>> children`  
  _public_
- `int index`
- `int index`
- `char letter`  
  _public_
- `char letter`
- `CharacterSequenceMatcher<Token> lookup`
- `CharacterSequenceMatcher<Token> lookup`
- `return null`
- `return null`
- `int size`
- `int size`
- `Token token`  
  _public_

#### Methods / Constructors

- **ctor** `add(index, lookup)`
- **ctor** `add(lookup)`
- **ctor** `addTail(token, depth, text, maxDepth, lookup)`
- **ctor** `addTail(token, depth, text, maxDepth, lookup)`
- **method** `void addTail(Token token, int depth, @Nonnull String text, int maxDepth, @Nonnull CharacterSequenceMatcher<Token> lookup)`  
  _private_
- **method** `void addToken(Token token, int depth, @Nonnull String text, int maxDepth)`  
  _protected_
- **ctor** `addToken(token, depth + 1, text, maxDepth)`
- **method** `void addToken(Token token, @Nonnull String text)`  
  _protected_
- **ctor** `addToken(token, depth + 1, text, maxDepth)`
- **ctor** `append(token, depth, text, maxDepth, ch)`
- **ctor** `append(token, depth, text, maxDepth, ch)`
- **method** `void append(Token token, int depth, @Nonnull String text, int maxDepth, char ch)`  
  _private_
- **method** `public CharacterSequenceMatcher()`
- **method** `public CharacterSequenceMatcher(char letter)`
- **method** `new CharacterSequenceMatcher(ch)`
- **method** `new CharacterSequenceMatcher(ch)`
- **ctor** `charAt(depth)`
- **ctor** `get(index)`
- **ctor** `get(index)`
- **ctor** `if(this.children == null)`
- **ctor** `if(index == size)`
- **ctor** `if(child.letter == ch)`
- **ctor** `if(depth == maxDepth)`
- **ctor** `if(child.token != null)`
- **ctor** `if(depth == maxDepth)`
- **ctor** `if(this.children != null)`
- **ctor** `if(letter > ch)`
- **method** `CharacterSequenceMatcher<Token> matchLetter(char ch)`  
  _protected_
- **method** `new ObjectArrayList()`
- **method** `new RuntimeException("Duplicate operator " + text)`
- **ctor** `size()`
- **ctor** `size()`
- **ctor** `while(index < size)`


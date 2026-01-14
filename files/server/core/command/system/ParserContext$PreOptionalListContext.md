# server/core/command/system/ParserContext$PreOptionalListContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/ParserContext$PreOptionalListContext.java`

## Types

### class `PreOptionalListContext`

```java
public class PreOptionalListContext
```

#### Fields

- `boolean hasReachedFirstMultiArgSeparator`  
  _private_
- `int i`
- `return null`
- `return null`
- `int numberOfListItems`  
  _private_
- `int numTokensPerArgument`  
  _private_
- `int numTokensSinceLastSeparator`  
  _private_
- `StringBuilder stringBuilder`
- `return this`
- `return this`
- `return this`
- `List<String> tokens`  
  _final_

#### Methods / Constructors

- **ctor** `add(token)`
- **ctor** `add(token)`
- **ctor** `add(token)`
- **method** `PreOptionalListContext addToken(@Nonnull String token, @Nonnull ParseResult parseResult)`  
  _public_
- **ctor** `append(Tokenizer.MULTI_ARG_SEPARATOR)`
- **ctor** `append("<-- *HERE* ... ]")`
- **ctor** `append(" ]")`
- **ctor** `for(int i = 0; i < this.tokens.size()`
- **method** `int getNumberOfListItems()`  
  _public_
- **method** `int getNumTokensPerArgument()`  
  _public_
- **method** `String getStringRepresentation(boolean asTooLongFailure)`  
  _private_
- **method** `String[] getTokens()`  
  _public_
- **ctor** `if(!this.hasReachedFirstMultiArgSeparator)`
- **ctor** `if(this.numTokensSinceLastSeparator != this.numTokensPerArgument)`
- **ctor** `if(this.numberOfListItems == 0)`
- **ctor** `if(this.hasReachedFirstMultiArgSeparator && this.numTokensSinceLastSeparator > this.numTokensPerArgument)`
- **ctor** `if(asTooLongFailure)`
- **ctor** `if(this.numberOfListItems > 10)`
- **method** `new ObjectArrayList()`
- **method** `new StringBuilder(Tokenizer.MULTI_ARG_BEGIN)`
- **ctor** `toArray(x$0 -> new String[x$0])`
- **ctor** `toString()`
- **ctor** `verifyNumberOfListItems(parseResult)`
- **ctor** `verifyNumberOfListItems(parseResult)`
- **method** `void verifyNumberOfListItems(@Nonnull ParseResult parseResult)`  
  _public_


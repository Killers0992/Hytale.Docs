# server/core/command/system/ParserContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/ParserContext.java`

## Types

### class `ParserContext`

```java
public class ParserContext
```

#### Fields

- `Matcher ARG_NAME_AND_VALUE_MATCHER`  
  _final_
- `Pattern ARG_NAME_AND_VALUE_PATTERN`  
  _final_
- `Matcher ARG_NAME_MATCHER`  
  _final_
- `Pattern ARG_NAME_PATTERN`  
  _final_
- `List<List<String>> args`
- `boolean beganParsingOptionals`
- `return false`
- `boolean hasEnteredListBefore`
- `boolean hasReachedFirstMultiArgSeparator`  
  _private_
- `int i`
- `int i`
- `int i1`
- `boolean inList`
- `String inputString`  
  _final_
- `boolean isListEndingAndStartingNew`
- `boolean isSingleValueList`
- `String lastInsertedOptionalArgName`  
  _private_
- `int MAX_LIST_ITEMS`  
  _final_
- `return null`
- `return null`
- `return null`
- `return null`
- `int numberOfListItems`  
  _private_
- `int numPreOptionalTokens`
- `int numPreOptSingleValueTokensBeforeListTokens`  
  _private_
- `int numTokensPerArgument`  
  _private_
- `int numTokensSinceLastSeparator`  
  _private_
- `ObjectIterator<PreOptionalListContext> objectIterator`
- `List<List<String>>> optionalArgs`
- `BooleanArrayList parameterForwardingMap`  
  _final_
- `PreOptionalListContext preOptionalListContext`
- `Int2ObjectMap<PreOptionalListContext> preOptionalListTokens`  
  _final_
- `Int2ObjectMap<String> preOptionalSingleValueTokens`  
  _final_
- `HashSet<String> SPECIAL_TOKENS`  
  _final_
- `StringBuilder stringBuilder`
- `StringBuilder stringBuilder`
- `int subCommandIndex`  
  _private_
- `return this`
- `return this`
- `return this`
- `String token`
- `List<String> tokens`  
  _final_
- `PreOptionalListContext value`
- `ObjectArrayList<String> values`
- `boolean wasLastTokenASpecialValue`

#### Methods / Constructors

- **ctor** `add(true)`
- **ctor** `add(true)`
- **ctor** `add(false)`
- **ctor** `add(value)`
- **ctor** `add(values)`
- **ctor** `add(value)`
- **ctor** `add(token)`
- **ctor** `add(token)`
- **ctor** `add(token)`
- **method** `void addNewOptionalArg(String name)`  
  _public_
- **ctor** `addToken(token, parseResult)`
- **method** `PreOptionalListContext addToken(@Nonnull String token, @Nonnull ParseResult parseResult)`  
  _public_
- **ctor** `append(" ")`
- **ctor** `append(" <--- *HERE!* ")`
- **ctor** `append(Tokenizer.MULTI_ARG_SEPARATOR)`
- **ctor** `append("<-- *HERE* ... ]")`
- **ctor** `append(" ]")`
- **ctor** `appendOptionalParameter(token, parseResult)`
- **method** `void appendOptionalParameter(@Nonnull String value, @Nonnull ParseResult parseResult)`  
  _public_
- **method** `new BooleanArrayList()`
- **ctor** `containsKey("confirm")`
- **ctor** `contextualizeTokens(tokens, parseResult)`
- **method** `void contextualizeTokens(@Nonnull List<String> tokens, @Nonnull ParseResult parseResult)`  
  _private_
- **method** `void convertToSubCommand()`  
  _public_
- **ctor** `entrySet()`
- **ctor** `for(int i = 0; i < tokens.size()`
- **ctor** `for(int i1 = 0; i1 < tokens.size()`
- **ctor** `for(int i = 0; i < this.tokens.size()`
- **ctor** `get(i)`
- **ctor** `get(this.lastInsertedOptionalArgName)`
- **ctor** `get(index)`
- **ctor** `get(index)`
- **ctor** `get(this.subCommandIndex)`
- **ctor** `get(this.subCommandIndex)`
- **ctor** `getBoolean(index)`
- **ctor** `getFirst()`
- **method** `String getFirstToken()`  
  _public_
- **method** `String getInputString()`  
  _public_
- **method** `int getNumberOfListItems()`  
  _public_
- **method** `int getNumPreOptionalTokens()`  
  _public_
- **method** `int getNumPreOptSingleValueTokensBeforeListTokens()`  
  _public_
- **method** `int getNumTokensPerArgument()`  
  _public_
- **method** `List<List<String>>>> getOptionalArgs()`
- **method** `PreOptionalListContext getPreOptionalListToken(int index)`  
  _public_
- **method** `String getPreOptionalSingleValueToken(int index)`  
  _public_
- **method** `String getStringRepresentation(boolean asTooLongFailure)`  
  _private_
- **method** `String[] getTokens()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(inList)`
- **ctor** `if(wasLastTokenASpecialValue && !isListEndingAndStartingNew)`
- **ctor** `if(i1 == i)`
- **method** `else if(beganParsingOptionals)`
- **method** `else if(inList)`
- **ctor** `if(!hasEnteredListBefore)`
- **ctor** `if(inList && !isSingleValueList)`
- **ctor** `if(!this.hasReachedFirstMultiArgSeparator)`
- **ctor** `if(this.numTokensSinceLastSeparator != this.numTokensPerArgument)`
- **ctor** `if(this.numberOfListItems == 0)`
- **ctor** `if(this.hasReachedFirstMultiArgSeparator && this.numTokensSinceLastSeparator > this.numTokensPerArgument)`
- **ctor** `if(asTooLongFailure)`
- **ctor** `if(this.numberOfListItems > 10)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `boolean isConfirmationSpecified()`  
  _public_
- **method** `boolean isHelpSpecified()`  
  _public_
- **method** `boolean isListToken(int index)`  
  _public_
- **ctor** `iterator()`
- **ctor** `matcher("")`
- **ctor** `matcher("")`
- **ctor** `next()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `ParserContext of(@Nonnull List<String> tokens, @Nonnull ParseResult parseResult)`  
  _static_
- **method** `public ParserContext(@Nonnull List<String> tokens, @Nonnull ParseResult parseResult)`
- **method** `new ParserContext(tokens, parseResult)`
- **ctor** `reset(token)`
- **ctor** `reset(token)`
- **ctor** `size()`
- **method** `new StringBuilder()`
- **method** `new StringBuilder(Tokenizer.MULTI_ARG_BEGIN)`
- **ctor** `toArray(x$0 -> new String[x$0])`
- **ctor** `toLowerCase()`
- **ctor** `toString()`
- **ctor** `verifyNumberOfListItems(parseResult)`
- **ctor** `verifyNumberOfListItems(parseResult)`
- **method** `void verifyNumberOfListItems(@Nonnull ParseResult parseResult)`  
  _public_

### class `PreOptionalListContext`

```java
static class PreOptionalListContext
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


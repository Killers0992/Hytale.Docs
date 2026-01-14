# server/core/command/system/Tokenizer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/Tokenizer.java`

## Types

### class `Tokenizer`

```java
public class Tokenizer
```

#### Fields

- `String argsStr`
- `char c`
- `String extraction`
- `boolean extractToken`
- `String[] firstSplit`
- `int i`
- `boolean inList`
- `Message MESSAGE_COMMANDS_PARSING_ERROR_UNBALANCED_QUOTES`  
  _final_
- `String MULTI_ARG_BEGIN`  
  _final_
- `char MULTI_ARG_BEGIN_CHAR`  
  _final_
- `String MULTI_ARG_END`  
  _final_
- `char MULTI_ARG_END_CHAR`  
  _final_
- `String MULTI_ARG_SEPARATOR`  
  _final_
- `char MULTI_ARG_SEPARATOR_CHAR`  
  _final_
- `char nextCharacter`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `ObjectArrayList<String> objectArrayList`
- `char quote`
- `String str`
- `String str`
- `int tokenStart`

#### Methods / Constructors

- **ctor** `add(firstSplit[0])`
- **ctor** `add(str)`
- **ctor** `add(str)`
- **ctor** `add(extraction)`
- **ctor** `add(extraction)`
- **ctor** `charAt(i)`
- **ctor** `charAt(i + 1)`
- **ctor** `fail(MESSAGE_COMMANDS_PARSING_ERROR_UNBALANCED_QUOTES)`
- **ctor** `for(int i = 0; i < argsStr.length()`
- **ctor** `if(firstSplit.length == 1)`
- **ctor** `if(quote != '\000')`
- **ctor** `if(quote == '\000')`
- **ctor** `if(quote == '"')`
- **ctor** `if(quote == '\000')`
- **ctor** `if(quote == '\'')`
- **ctor** `if(quote != '\000')`
- **ctor** `if(inList)`
- **ctor** `if(quote != '\000')`
- **ctor** `if(!inList)`
- **ctor** `if(quote != '\000')`
- **ctor** `if(extractToken)`
- **ctor** `if(quote != '\000')`
- **ctor** `length()`
- **method** `new ObjectArrayList()`
- **method** `List<String> parseArguments(@Nonnull String input, @Nonnull ParseResult parseResult)`  
  _static_
- **ctor** `substring(0, i)`
- **ctor** `substring(tokenStart, i + 1)`
- **ctor** `substring(tokenStart, i + 1)`
- **ctor** `substring(tokenStart, i)`
- **ctor** `substring(tokenStart, i)`
- **ctor** `switch(c)`
- **ctor** `switch(nextCharacter)`
- **ctor** `translation("server.commands.parsing.error.unbalancedQuotes")`
- **ctor** `valueOf(',')`
- **ctor** `valueOf('[')`
- **ctor** `valueOf(']')`


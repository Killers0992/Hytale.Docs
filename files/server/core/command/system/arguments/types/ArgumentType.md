# server/core/command/system/arguments/types/ArgumentType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/ArgumentType.java`

## Types

### class `ArgumentType`

```java
abstract class ArgumentType implements SuggestionProvider /* */
```

#### Fields

- `Message argumentUsage`  
  _final_
- `String[] EMPTY_EXAMPLES`  
  _final_
- `String[] examples`  
  _final_
- `return false`
- `Message name`  
  _final_
- `int numberOfParameters`  
  _protected_

#### Methods / Constructors

- **method** `protected ArgumentType(@Nonnull Message name, @Nonnull Message argumentUsage, int numberOfParameters, @Nullable String... examples)`
- **method** `protected ArgumentType(@Nonnull String name, @Nonnull Message argumentUsage, int numberOfParameters, @Nullable String... examples)`
- **method** `protected ArgumentType(String name, @Nonnull String argumentUsage, int numberOfParameters, @Nullable String... examples)`
- **method** `Message getArgumentUsage()`  
  _public_
- **method** `String[] getExamples()`  
  _public_
- **method** `Message getName()`  
  _public_
- **method** `int getNumberOfParameters()`  
  _public_
- **ctor** `if(numberOfParameters < 0)`
- **method** `new IllegalArgumentException("You cannot have less than 0 parameters for a argument type")`
- **method** `boolean isListArgument()`  
  _public_
- **method** `DataType parse(@Nonnull String[] paramArrayOfString, @Nonnull ParseResult paramParseResult)`  
  _abstract_
- **method** `DataType processedGet(CommandSender sender, CommandContext context, Argument<?, DataType> argument)`  
  _public_
- **method** `void suggest(@Nonnull CommandSender sender, @Nonnull String textAlreadyEntered, int numParametersTyped, @Nonnull SuggestionResult result)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new UnsupportedOperationException("This method has not yet been implemented in the subclass, please implement it or do not call it")`


# server/core/command/system/arguments/system/Argument.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/system/Argument.java`

## Types

### class `Argument`

```java
abstract class Argument extends Argument<Arg, DataType>, DataType> /* */
```

#### Fields

- `ArgumentType<DataType> argumentType`  
  _final_
- `AbstractCommand commandRegisteredTo`  
  _final_
- `String description`  
  _final_
- `String name`  
  _final_
- `CommandValidationResults results`
- `SuggestionProvider suggestionProvider`  
  _private_
- `SuggestionResult suggestionResult`
- `String textAlreadyEnteredAsSingleString`
- `List<Validator<DataType>> validators`  
  _private_

#### Methods / Constructors

- **ctor** `add(validator)`
- **method** `Arg addValidator(@Nonnull Validator<DataType> validator)`  
  _public_
- **ctor** `Argument(@Nonnull AbstractCommand commandRegisteredTo, @Nonnull String name, @Nullable String description, @Nonnull ArgumentType<DataType> argumentType)`
- **ctor** `for(Validator<DataType> validator : this.validators)`
- **method** `DataType get(@Nonnull CommandContext context)`  
  _public_
- **ctor** `get(this)`
- **method** `ArgumentType<DataType> getArgumentType()`  
  _public_
- **method** `AbstractCommand getCommandRegisteredTo()`  
  _public_
- **method** `String getDescription()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `DataType getProcessed(@Nonnull CommandContext context)`  
  _public_
- **method** `List<String> getSuggestions(@Nonnull CommandSender sender, @Nonnull String[] textAlreadyEntered)`  
  _public_
- **ctor** `getSuggestions()`
- **method** `return getThis()`
- **method** `Arg getThis()`  
  _abstract_
- **method** `return getThis()`
- **method** `Message getUsageMessage()`  
  _abstract_
- **method** `Message getUsageOneLiner()`  
  _abstract_
- **ctor** `if(this.validators == null)`
- **ctor** `if(this.suggestionProvider != null)`
- **method** `new IllegalStateException("Cannot add validators after command has already completed registration")`
- **method** `new IllegalStateException("Cannot add a SuggestionProvider after command has already completed registration")`
- **method** `new ObjectArrayList()`
- **ctor** `processResults(parseResult)`
- **method** `boolean provided(@Nonnull CommandContext context)`  
  _public_
- **ctor** `provided(this)`
- **method** `Arg suggest(@Nonnull SuggestionProvider suggestionProvider)`  
  _public_
- **ctor** `suggest(sender, textAlreadyEnteredAsSingleString, textAlreadyEntered.length, suggestionResult)`
- **ctor** `suggest(sender, textAlreadyEnteredAsSingleString, textAlreadyEntered.length, suggestionResult)`
- **method** `new SuggestionResult()`
- **method** `String toString()`  
  _public_
- **method** `void validate(@Nonnull DataType data, @Nonnull ParseResult parseResult)`  
  _public_


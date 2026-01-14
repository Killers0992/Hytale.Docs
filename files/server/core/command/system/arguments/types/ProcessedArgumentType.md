# server/core/command/system/arguments/types/ProcessedArgumentType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/ProcessedArgumentType.java`

## Types

### class `ProcessedArgumentType`

```java
abstract class ProcessedArgumentType extends ArgumentType<OutputType> /* */
```

#### Fields

- `ArgumentType<InputType> inputTypeArgumentType`  
  _final_
- `return null`
- `return null`
- `OutputType outputType`
- `return outputType`
- `InputType parsedData`

#### Methods / Constructors

- **method** `ArgumentType<InputType> getInputTypeArgumentType()`  
  _public_
- **method** `boolean isListArgument()`  
  _public_
- **ctor** `isListArgument()`
- **method** `OutputType parse(@Nonnull String[] input, @Nonnull ParseResult parseResult)`  
  _public_
- **ctor** `parse(input, parseResult)`
- **method** `public ProcessedArgumentType(String name, Message argumentUsage, @Nonnull ArgumentType<InputType> inputTypeArgumentType, @Nullable String... examples)`
- **ctor** `processInput(parsedData)`
- **method** `OutputType processInput(InputType paramInputType)`  
  _abstract_
- **ctor** `super(name, argumentUsage, inputTypeArgumentType.numberOfParameters, examples)`


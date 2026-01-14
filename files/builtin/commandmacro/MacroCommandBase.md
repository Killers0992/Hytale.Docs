# builtin/commandmacro/MacroCommandBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/commandmacro/MacroCommandBase.java`

## Types

### class `MacroCommandBase`

```java
public class MacroCommandBase extends AbstractAsyncCommand
```

#### Fields

- `?> argument`
- `?> argument`
- `?>> arguments`
- `String command`
- `String command`
- `List<MacroCommandReplacement>>> commandReplacements`
- `CommandSender commandSender`
- `CompletableFuture<Void> completableFuture`
- `return completableFuture`
- `String> defaultValueStrings`
- `FlagArg flagArg`
- `int i`
- `HytaleLogger LOGGER`  
  _final_
- `String macro`
- `Matcher matcher`
- `return null`
- `ObjectArrayList<String> objectArrayList`
- `OptionalArg optionalArg`
- `D parsedData`
- `ParseResult parseResult`
- `Pattern regexBracketPattern`  
  _final_
- `MacroCommandReplacement replacement`
- `ObjectArrayList<MacroCommandReplacement> replacements`
- `List<MacroCommandReplacement> replacements`
- `String replacementSubstring`
- `RequiredArg requiredArg`
- `Matcher reset`
- `String result`
- `boolean shouldInject`
- `String[] splitByColons`
- `String stringToInject`

#### Methods / Constructors

- **ctor** `add(replacement)`
- **ctor** `add(command)`
- **ctor** `addAliases(aliases)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(MacroCommandParameter parameter : parameters)`
- **ctor** `for(int i = 0; i < commands.length; i++)`
- **ctor** `for(Pair<String, List<MacroCommandReplacement>> stringListPair : this.commandReplacements)`
- **ctor** `for(MacroCommandReplacement replacement : replacements)`
- **ctor** `for(String command : objectArrayList)`
- **ctor** `forEnclosingClass()`
- **ctor** `getName()`
- **ctor** `getOptionalArgumentKey()`
- **ctor** `group(1)`
- **ctor** `if(aliases != null)`
- **ctor** `if(parameters != null)`
- **ctor** `if(argument instanceof com.hypixel.hytale.server.core.command.system.arguments.system.DefaultArg)`
- **method** `new IllegalArgumentException("Cannot have more than one colon in a macro command parameter: '" + result + "'")`
- **ctor** `key()`
- **method** `public MacroCommandBase(@Nonnull String name, @Nullable String[] aliases, @Nonnull String description, @Nullable MacroCommandParameter[] parameters, @Nonnull String[] commands)`
- **method** `new MacroCommandReplacement(result, replacementSubstring)`
- **method** `new MacroCommandReplacement(splitByColons[1], replacementSubstring, splitByColons[0])`
- **ctor** `matcher("")`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ParseResult()`
- **ctor** `put(name, defaultValue)`
- **ctor** `replaceAll("\\\\\\{", "{")`
- **ctor** `reset(command)`
- **ctor** `sender()`
- **ctor** `split(":")`
- **ctor** `super(name, description)`
- **ctor** `switch(splitByColons.length)`
- **ctor** `value()`
- **method** `?> withDefaultArg(String name, String description, @Nonnull ArgumentType<D> argumentType, @Nonnull String defaultValue, String defaultValueDescription, @Nonnull ParseResult parseResult)`
- **ctor** `withDefaultArg(name, description, argumentType, parsedData, defaultValueDescription)`


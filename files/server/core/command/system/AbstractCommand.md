# server/core/command/system/AbstractCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/AbstractCommand.java`

## Types

### class `AbstractCommand`

```java
abstract class AbstractCommand
```

#### Fields

- `?>> abbreviationMapBuilder`
- `String alias`
- `Set<String> aliases`  
  _final_
- `boolean allowsExtraArguments`  
  _private_
- `boolean anyPermissible`
- `String[] argParameters`
- `?>> argumentAbbreviationMap`
- `String COLOR_STRING_ARG_OPTIONAL`  
  _final_
- `String COLOR_STRING_ARG_REQUIRED`  
  _final_
- `AbstractCommand command`
- `CommandContext commandContext`
- `HashSet<String> commandNames`
- `CommandOwner commandOwner`
- `String commandSuggestionPrefix`
- `AbstractCommand commandVariant`
- `ObjectBooleanPair<CompletableFuture<Void>> completableFutureBooleanPair`
- `String CONFIRM_ARG_TAG`  
  _final_
- `int currentReqArgIndex`
- `DefaultArg<?> defaultArg`
- `String description`  
  _final_
- `String description`
- `String descriptionMessage`
- `String[] EMPTY_STRING_ARRAY`  
  _final_
- `Int2ObjectMap.Entry<AbstractCommand> entry`
- `return false`
- `String firstToken`
- `String fullyQualifiedName`
- `return generatedPermission`
- `boolean hasBeenRegistered`  
  _private_
- `int i`
- `int i`
- `String indent`
- `int k`
- `HytaleLogger LOGGER`  
  _final_
- `Message message`
- `return message`
- `Message MESSAGE_COMMAND_SINGLEPLAYER`  
  _final_
- `Message MESSAGE_COMMANDS_HELP_NO_PERMISSIBLE_SUB_COMMAND`  
  _final_
- `Message MESSAGE_COMMANDS_PARSING_ERROR_ATTEMPTED_UNSAFE`  
  _final_
- `Message MESSAGE_COMMANDS_PARSING_ERROR_NO_PERMISSION_FOR_COMMAND`  
  _final_
- `Message MESSAGE_COMMANDS_PARSING_USAGE_REQUIRES_CONFIRMATION`  
  _final_
- `Message message1`
- `return message1`
- `String name`  
  _final_
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `int numberOfPreOptionalTokens`
- `Object2ObjectOpenHashMap object2ObjectOpenHashMap`
- `List<List<String>>>> objectBidirectionalIterator`
- `ObjectIterator<AbstractCommand> objectIterator`
- `ObjectIterator<AbstractCommand> objectIterator`
- `ObjectIterator<AbstractCommand> objectIterator`
- `ObjectIterator<Int2ObjectMap.Entry<AbstractCommand>> objectIterator`
- `ObjectIterator<AbstractCommand> objectIterator`
- `?> optionalArg`
- `List<List<String>>> optionalArgContext`
- `String[] optionalArgParseValues`
- `return optionalArgument`
- `?>> optionalArguments`
- `List<List<String>> optionalArgValues`
- `CommandOwner owner`  
  _private_
- `AbstractCommand parentCommand`  
  _private_
- `String permission`  
  _private_
- `String permission`
- `List<String> permissionGroups`  
  _private_
- `List<String> permissionGroups`
- `PluginBase plugin`
- `String prefix`
- `ParserContext.PreOptionalListContext preOptionalTokenContext`
- `return requiredArgument`
- `List<RequiredArg<?>> requiredArguments`  
  _final_
- `boolean requiresConfirmation`  
  _final_
- `MatchResult result`
- `return result`
- `MatchResult result`
- `return result`
- `String selfNode`
- `AbstractCommand subCommand`
- `String subCommandName`
- `AbstractCommand> subCommands`
- `String> subCommandsAliases`
- `String suggestedCommands`
- `int totalNumRequiredParameters`  
  _private_
- `return true`
- `return true`
- `return true`
- `boolean unavailableInSingleplayer`  
  _private_
- `String usageDescription`
- `List<String> values`
- `AbstractCommand variantCommand`
- `AbstractCommand variantCommand`
- `AbstractCommand variantCommand`
- `Int2ObjectMap<AbstractCommand> variantCommands`  
  _final_
- `AbstractCommand variantWithSameNumRequiredParameters`

#### Methods / Constructors

- **method** `protected AbstractCommand(@Nullable String name, @Nullable String description, boolean requiresConfirmation)`
- **method** `protected AbstractCommand(@Nullable String name, @Nullable String description)`
- **method** `protected AbstractCommand(@Nullable String description)`
- **method** `CompletableFuture<Void> acceptCall(@Nonnull CommandSender sender, @Nonnull ParserContext parserContext, @Nonnull ParseResult parseResult)`  
  _public_
- **method** `return acceptCall0(sender, parserContext, parseResult)`
- **method** `CompletableFuture<Void> acceptCall0(@Nonnull CommandSender sender, @Nonnull ParserContext parserContext, @Nonnull ParseResult parseResult)`  
  _private_
- **ctor** `add(this.permission)`
- **method** `void addAliases(@Nonnull String... aliases)`  
  _public_
- **method** `void addSubCommand(@Nonnull AbstractCommand command)`  
  _public_
- **method** `void addUsageVariant(@Nonnull AbstractCommand command)`  
  _public_
- **ctor** `asList(groups)`
- **ctor** `build()`
- **method** `boolean canGeneratePermission()`  
  _protected_
- **ctor** `checkForExecutingSubcommands(sender, parserContext, parseResult, numberOfPreOptionalTokens)`
- **method** `ObjectBooleanPair<CompletableFuture<Void>> checkForExecutingSubcommands(@Nonnull CommandSender sender, @Nonnull ParserContext parserContext, @Nonnull ParseResult parseResult, int numberOfPreOptionalTokens)`  
  _private_
- **method** `void completeRegistration()`  
  _public_
- **ctor** `completeRegistration()`
- **ctor** `completeRegistration()`
- **ctor** `convertToSubCommand()`
- **ctor** `convertToSubCommand()`
- **ctor** `convertToSubCommand()`
- **method** `int countParents()`  
  _public_
- **ctor** `create()`
- **ctor** `createOptionalArgumentAbbreviationMap()`
- **method** `void createOptionalArgumentAbbreviationMap()`  
  _private_
- **method** `return execute(commandContext)`
- **method** `CompletableFuture<Void> execute(@Nonnull CommandContext paramCommandContext)`  
  _abstract_
- **ctor** `fail(MESSAGE_COMMANDS_PARSING_ERROR_NO_PERMISSION_FOR_COMMAND)`
- **ctor** `fail(MESSAGE_COMMAND_SINGLEPLAYER)`
- **ctor** `fail(MESSAGE_COMMANDS_PARSING_ERROR_ATTEMPTED_UNSAFE)`
- **ctor** `for(String group : permissionGroups)`
- **ctor** `for(String alias : this.aliases)`
- **ctor** `for(RequiredArg<?> opt : this.requiredArguments)`
- **ctor** `for(String alias : aliases)`
- **ctor** `for(String alias : command.aliases)`
- **ctor** `for(RequiredArg<?> requiredArgument : this.requiredArguments)`
- **ctor** `for(int i = 0; i < optionalArgValues.size()`
- **ctor** `for(int k = 0; k < values.size()`
- **ctor** `for(RequiredArg<?> requiredArgument : this.requiredArguments)`
- **ctor** `forEnclosingClass()`
- **ctor** `generatePermission()`
- **method** `String generatePermission()`  
  _private_
- **method** `String generatePermissionNode()`  
  _protected_
- **ctor** `generatePermissionNode()`
- **ctor** `get(subCommandName)`
- **ctor** `get(subCommandName)`
- **ctor** `get(numberOfPreOptionalTokens)`
- **ctor** `get(i)`
- **ctor** `get(k)`
- **method** `Set<String> getAliases()`  
  _public_
- **ctor** `getBasePermission()`
- **ctor** `getDescription()`
- **method** `String getDescription()`  
  _public_
- **ctor** `getFirstToken()`
- **method** `String getFullyQualifiedName()`  
  _public_
- **ctor** `getFullyQualifiedName()`
- **ctor** `getFullyQualifiedName()`
- **ctor** `getFullyQualifiedName()`
- **ctor** `getMessage(language, this.description)`
- **ctor** `getMessage(language, description)`
- **method** `String getName()`  
  _public_
- **ctor** `getNumberOfParameters()`
- **ctor** `getNumberOfParameters()`
- **ctor** `getNumPreOptionalTokens()`
- **method** `CommandOwner getOwner()`  
  _public_
- **ctor** `getPermission()`
- **method** `String getPermission()`  
  _public_
- **method** `List<String> getPermissionGroups()`  
  _public_
- **method** `Set<String>> getPermissionGroupsRecursive()`
- **ctor** `getPreOptionalListToken(currentReqArgIndex)`
- **ctor** `getPreOptionalSingleValueToken(0)`
- **ctor** `getPreOptionalSingleValueToken(currentReqArgIndex)`
- **method** `List<RequiredArg<?>> getRequiredArguments()`  
  _public_
- **method** `AbstractCommand> getSubCommands()`
- **method** `Message getUsageShort(@Nonnull CommandSender sender, boolean fullyQualify)`  
  _public_
- **method** `Message getUsageString(@Nonnull CommandSender sender)`  
  _public_
- **ctor** `getValue()`
- **method** `boolean hasBeenRegistered()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **method** `boolean hasPermission(@Nonnull CommandSender sender)`  
  _public_
- **ctor** `hasPermission(sender)`
- **ctor** `if(requiresConfirmation)`
- **ctor** `if(this.parentCommand != null)`
- **ctor** `if(commandOwner instanceof PluginBase)`
- **ctor** `if(this.owner instanceof CommandManager)`
- **ctor** `if(permissionGroups == null && this.parentCommand != null)`
- **ctor** `if(permissionGroups != null && this.permission != null)`
- **ctor** `if(this.description != null)`
- **ctor** `if(description != null)`
- **ctor** `if(value instanceof DefaultArg)`
- **ctor** `if(this.parentCommand != null)`
- **ctor** `if(command.parentCommand != null)`
- **ctor** `if(variantWithSameNumRequiredParameters != null)`
- **ctor** `if(this instanceof com.hypixel.hytale.server.core.command.system.basecommands.AbstractCommandCollection && numberOfPreOptionalTokens != 0)`
- **ctor** `if(this.unavailableInSingleplayer && Constants.SINGLEPLAYER)`
- **ctor** `if(this.allowsExtraArguments)`
- **ctor** `if(numberOfPreOptionalTokens < this.totalNumRequiredParameters)`
- **method** `else if(this.totalNumRequiredParameters != numberOfPreOptionalTokens)`
- **ctor** `if(subCommandName != null)`
- **ctor** `if(subCommand != null)`
- **ctor** `if(alias != null)`
- **ctor** `if(this.totalNumRequiredParameters != numberOfPreOptionalTokens && commandVariant != null)`
- **ctor** `if(optionalArg == null)`
- **ctor** `if(!anyPermissible)`
- **method** `new IllegalArgumentException("Unknown owner type, please use PluginBase or CommandManager")`
- **method** `new IllegalArgumentException("Cannot add a subcommand with no name")`
- **method** `new IllegalArgumentException("Cannot re-use subcommands. Only one parent command allowed for each subcommand")`
- **method** `new IllegalArgumentException("Cannot have multiple subcommands with the same name")`
- **method** `new IllegalArgumentException("Command has same name as existing command alias for command: " + command.name)`
- **method** `new IllegalArgumentException("Cannot specify a subcommand alias with the same name as an existing command or alias: " + alias)`
- **method** `new IllegalArgumentException("Cannot add a variant command with a name, use the description-only constructor")`
- **method** `new IllegalArgumentException("Cannot re-use variant commands. Only one parent command allowed for each variant command")`
- **method** `new IllegalArgumentException("Cannot re-use arguments")`
- **method** `new IllegalArgumentException("Cannot re-use arguments")`
- **method** `new IllegalStateException("Cannot add aliases when a command has already completed registration")`
- **method** `new IllegalStateException("Cannot add aliases to a command with no name")`
- **method** `new IllegalStateException("Cannot add new subcommands when a command has already completed registration")`
- **method** `new IllegalStateException("Cannot add a subcommand to a variant command, can only add subcommands to named commands")`
- **method** `new IllegalStateException("Cannot add new variants when a command has already completed registration")`
- **method** `new IllegalStateException("Cannot add a command variant to a variant command, can only add variants to named commands")`
- **method** `new IllegalStateException("Cannot add new arguments when a command has already completed registration")`
- **method** `new IllegalStateException("Cannot add new arguments when a command has already completed registration")`
- **ctor** `insert(this.name)`
- **ctor** `insert(MESSAGE_COMMANDS_HELP_NO_PERMISSIBLE_SUB_COMMAND)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `boolean isVariant()`  
  _public_
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `left()`
- **ctor** `log("Generated missing permission '" + generatedPermission + "'.")`
- **method** `MatchResult matches(@Nonnull String language, @Nonnull String search, int termDepth)`  
  _public_
- **method** `return matches(language, search, termDepth, 0)`
- **method** `MatchResult matches(@Nonnull String language, @Nonnull String search, int termDepth, int depth)`  
  _private_
- **ctor** `matches(language, search, termDepth, depth + 1)`
- **ctor** `matches(language, search, termDepth, depth + 1)`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **ctor** `of(termDepth, depth, 0, this.name, search)`
- **ctor** `of(termDepth, depth, 1, alias, search)`
- **ctor** `of(termDepth, depth, 3, alias, search)`
- **ctor** `of(termDepth, depth, 4, descriptionMessage, search)`
- **ctor** `of(termDepth, depth, 5, usageDescription, search)`
- **ctor** `of(null, false)`
- **ctor** `processOptionalArguments(parserContext, parseResult, commandContext)`
- **method** `void processOptionalArguments(@Nonnull ParserContext parserContext, @Nonnull ParseResult parseResult, @Nonnull CommandContext commandContext)`  
  _private_
- **ctor** `processRequiredArguments(parserContext, parseResult, commandContext)`
- **method** `void processRequiredArguments(@Nonnull ParserContext parserContext, @Nonnull ParseResult parseResult, @Nonnull CommandContext commandContext)`  
  _private_
- **ctor** `put(alias, abstractOptionalArg)`
- **ctor** `put(command.name, command)`
- **ctor** `put(alias, command.name)`
- **ctor** `put(command.totalNumRequiredParameters, command)`
- **method** `void putRecursivePermissionGroups(@Nonnull Map<String, Set<String>> permissionsByGroup)`  
  _public_
- **ctor** `putRecursivePermissionGroups(permissionsByGroup)`
- **method** `R registerOptionalArg(@Nonnull R optionalArgument)`
- **method** `R registerRequiredArg(@Nonnull R requiredArgument)`
- **method** `void requirePermission(@Nonnull String permission)`  
  _public_
- **ctor** `return(this.name == null)`
- **method** `void setAllowsExtraArguments(boolean allowsExtraArguments)`  
  _public_
- **method** `void setOwner(@Nonnull CommandOwner owner)`  
  _public_
- **ctor** `setOwner(owner)`
- **ctor** `setOwner(owner)`
- **method** `void setPermissionGroup(@Nullable GameMode gameMode)`  
  _protected_
- **method** `void setPermissionGroups(@Nonnull String... groups)`  
  _protected_
- **method** `void setUnavailableInSingleplayer(boolean unavailableInSingleplayer)`  
  _protected_
- **ctor** `this(name, description, false)`
- **ctor** `this(null, description)`
- **ctor** `toLowerCase()`
- **ctor** `toLowerCase()`
- **ctor** `toLowerCase()`
- **ctor** `translation("server.commands.help.noPermissibleSubCommand")`
- **ctor** `translation("server.commands.parsing.error.noPermissionForCommand")`
- **ctor** `translation("server.commands.parsing.error.attemptedUnsafe")`
- **ctor** `translation("server.commands.parsing.usage.requiresConfirmation")`
- **ctor** `translation("server.commands.parsing.error.unavailableInSingleplayer")`
- **method** `void validateDefaultArguments(@Nonnull ParseResult parseResult)`  
  _private_
- **ctor** `validateDefaultValue(parseResult)`
- **method** `void validateVariantNumberOfRequiredParameters(@Nonnull ParseResult result)`  
  _private_
- **ctor** `verifyArgumentDependencies(commandContext, parseResult)`
- **method** `DefaultArg<D> withDefaultArg(String name, String description, ArgumentType<D> argType, @Nullable D defaultValue, String defaultValueDescription)`
- **method** `W withDefaultArg(@Nonnull String name, @Nonnull String description, @Nonnull ArgWrapper<W, D> wrapper, D defaultValue, @Nonnull String defaultValueDescription)`
- **method** `FlagArg withFlagArg(@Nonnull String name, @Nonnull String description)`  
  _public_
- **method** `DefaultArg<List<D>> withListDefaultArg(@Nonnull String name, @Nonnull String description, @Nonnull ArgumentType<D> argType, List<D> defaultValue, @Nonnull String defaultValueDescription)`
- **method** `OptionalArg<List<D>> withListOptionalArg(@Nonnull String name, @Nonnull String description, @Nonnull ArgumentType<D> argType)`
- **method** `RequiredArg<List<D>> withListRequiredArg(@Nonnull String name, @Nonnull String description, @Nonnull ArgumentType<D> argType)`
- **method** `OptionalArg<D> withOptionalArg(@Nonnull String name, @Nonnull String description, @Nonnull ArgumentType<D> argType)`
- **method** `W withOptionalArg(@Nonnull String name, @Nonnull String description, @Nonnull ArgWrapper<W, D> wrapper)`
- **method** `RequiredArg<D> withRequiredArg(@Nonnull String name, @Nonnull String description, @Nonnull ArgumentType<D> argType)`
- **method** `W withRequiredArg(@Nonnull String name, @Nonnull String description, @Nonnull ArgWrapper<W, D> wrapper)`


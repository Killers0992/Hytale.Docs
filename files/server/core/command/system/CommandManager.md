# server/core/command/system/CommandManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/CommandManager.java`

## Types

### class `CommandManager`

```java
public class CommandManager implements CommandOwner
```

#### Fields

- `String> aliases`
- `AbstractCommand command`
- `CommandException commandException`
- `CompletableFuture<Void> commandFuture`
- `String commandName`
- `AbstractCommand> commandRegistration`
- `int endIndex`
- `String errorMessage`
- `Message errorMsg`
- `return false`
- `CompletableFuture<Void> future`
- `return future`
- `GeneralCommandException generalException`
- `CommandManager instance`  
  _static_
- `return instance`
- `String key`
- `HytaleLogger LOGGER`  
  _final_
- `String messageText`
- `String name`
- `return null`
- `Set<String>> object2ObjectOpenHashMap`
- `String oldName`
- `ParserContext parserContext`
- `ParseResult parseResult`
- `Set<String> permissionsForGroup`
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `AbstractCommand remove`
- `Store<EntityStore> store`
- `Thread thread`
- `List<String> tokens`
- `return true`

#### Methods / Constructors

- **ctor** `acceptCall(commandSender, parserContext, parseResult)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Throwable t)`
- **ctor** `clear()`
- **method** `public CommandManager()`
- **ctor** `complete(null)`
- **ctor** `complete(null)`
- **ctor** `complete(null)`
- **ctor** `complete(null)`
- **ctor** `complete(aVoid)`
- **ctor** `complete(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completeExceptionally(throwable)`
- **ctor** `completeExceptionally(t)`
- **ctor** `completeRegistration()`
- **method** `Set<String>> createVirtualPermissionGroups()`
- **ctor** `currentThread()`
- **ctor** `forEnclosingClass()`
- **method** `CommandManager get()`  
  _static_
- **ctor** `get(commandName)`
- **ctor** `get(commandName)`
- **ctor** `get(key)`
- **method** `AbstractCommand> getCommandRegistration()`
- **ctor** `getMessage()`
- **ctor** `getMessageText()`
- **ctor** `getName()`
- **ctor** `getName()`
- **method** `String getName()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getStore()`
- **method** `CompletableFuture<Void> handleCommand(@Nonnull PlayerRef playerRef, @Nonnull String command)`  
  _public_
- **method** `CompletableFuture<Void> handleCommand(@Nonnull CommandSender commandSender, @Nonnull String commandString)`  
  _public_
- **method** `CompletableFuture<Void> handleCommands(@Nonnull CommandSender sender, @Nonnull Deque<String> commands)`  
  _public_
- **method** `return handleCommands0(sender, commands)`
- **method** `CompletableFuture<Void> handleCommands0(@Nonnull CommandSender sender, @Nonnull Deque<String> commands)`  
  _private_
- **ctor** `if(e instanceof GeneralCommandException)`
- **ctor** `if(messageText != null)`
- **ctor** `if(remove != null)`
- **ctor** `if(command == null)`
- **ctor** `if(command == null)`
- **ctor** `if(commandFuture != null)`
- **ctor** `if(throwable != null)`
- **ctor** `if(t instanceof CommandException)`
- **ctor** `if(throwable instanceof CommandException)`
- **method** `new IllegalArgumentException("Registered commands must define a name")`
- **ctor** `indexOf(' ')`
- **method** `boolean isInternalException(@Nonnull Throwable throwable)`  
  _static_
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `of(tokens, parseResult)`
- **ctor** `parseArguments(commandInput, parseResult)`
- **method** `new ParseResult()`
- **ctor** `put(alias, name)`
- **ctor** `register(command)`
- **method** `CommandRegistration register(@Nonnull AbstractCommand command)`  
  _public_
- **method** `void registerCommands()`  
  _public_
- **method** `void registerSystemCommand(@Nonnull AbstractCommand command)`  
  _public_
- **ctor** `remove(name)`
- **ctor** `remove(alias)`
- **ctor** `requireNonNull(commandSender, "Command sender must not be null!")`
- **ctor** `requireNonNull(commandString, "Command must not be null!")`
- **ctor** `runCommand(commandSender, commandString, command, future)`
- **method** `void runCommand(@Nonnull CommandSender commandSender, @Nonnull String commandInput, @Nonnull AbstractCommand abstractCommand, @Nonnull CompletableFuture<Void> future)`  
  _private_
- **ctor** `sendMessages(commandSender)`
- **ctor** `sendMessages(commandSender)`
- **ctor** `sendMessages(commandSender)`
- **ctor** `sendTranslatedMessage(commandSender)`
- **ctor** `setName(oldName + " -- Running: " + oldName)`
- **ctor** `setName(oldName)`
- **ctor** `setOwner(this)`
- **method** `void shutdown()`  
  _public_
- **ctor** `toLowerCase()`


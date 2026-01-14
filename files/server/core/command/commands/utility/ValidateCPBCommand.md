# server/core/command/commands/utility/ValidateCPBCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/ValidateCPBCommand.java`

## Types

### class `ValidateCPBCommand`

```java
public class ValidateCPBCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `String FAILED_TO_FIND_BLOCK`  
  _final_
- `CompletableFuture[] futures`
- `ObjectArrayList objectArrayList`
- `String path`
- `OptionalArg<String> pathArg`  
  _final_
- `Stream<Path> stream`
- `throw throwable`
- `String UNABLE_TO_LOAD_MODEL`  
  _final_

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **method** `void convertPrefabs(@Nonnull CommandContext context, @Nonnull Path assetPath)`  
  _static_
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `join()`
- **method** `new ObjectArrayList()`
- **ctor** `sneakyThrow(e)`
- **ctor** `super("validatecpb", "server.commands.validatecpb.desc")`
- **ctor** `toArray(x$0 -> new CompletableFuture[x$0])`
- **method** `public ValidateCPBCommand()`
- **ctor** `walk(assetPath, FileUtil.DEFAULT_WALK_TREE_OPTIONS_ARRAY)`


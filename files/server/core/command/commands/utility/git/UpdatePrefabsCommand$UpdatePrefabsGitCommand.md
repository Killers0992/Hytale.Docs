# server/core/command/commands/utility/git/UpdatePrefabsCommand$UpdatePrefabsGitCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/git/UpdatePrefabsCommand$UpdatePrefabsGitCommand.java`

## Types

### class `UpdatePrefabsGitCommand`

```java
abstract class UpdatePrefabsGitCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `String[][] cmds`
- `String commandDisplay`
- `Path gitPath`
- `String line`
- `Path parent`
- `Path prefabsPath`
- `Process process`
- `BufferedReader reader`
- `String senderDisplayName`

#### Methods / Constructors

- **ctor** `catch(InterruptedException e)`
- **ctor** `catch(IOException e)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(String[] processCommand : cmds)`
- **method** `String[][] getCommands(@Nonnull String paramString)`  
  _abstract_
- **ctor** `getCommands(senderDisplayName)`
- **ctor** `getDisplayName()`
- **ctor** `getParent(prefabsPath)`
- **ctor** `getServerPrefabsPath()`
- **ctor** `if(gitPath == null)`
- **ctor** `interrupt()`
- **ctor** `start()`
- **ctor** `super(name, description)`
- **method** `protected UpdatePrefabsGitCommand(@Nonnull String name, @Nonnull String description)`
- **ctor** `waitFor()`


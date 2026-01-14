# server/core/command/commands/utility/git/UpdateAssetsCommand$UpdateAssetsGitCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/git/UpdateAssetsCommand$UpdateAssetsGitCommand.java`

## Types

### class `UpdateAssetsGitCommand`

```java
abstract class UpdateAssetsGitCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `Path assetPath`
- `String commandDisplay`
- `Path gitPath`
- `String line`
- `Path parent`
- `Process process`
- `String[] processCommand`
- `BufferedReader reader`

#### Methods / Constructors

- **ctor** `catch(InterruptedException e)`
- **ctor** `catch(IOException e)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **method** `String[] getCommand(@Nonnull Path paramPath)`  
  _abstract_
- **ctor** `getCommand(gitPath)`
- **ctor** `getHytaleAssetsPath()`
- **ctor** `if(gitPath == null)`
- **ctor** `interrupt()`
- **ctor** `start()`
- **ctor** `super(name, description)`
- **method** `protected UpdateAssetsGitCommand(@Nonnull String name, @Nonnull String description)`
- **ctor** `waitFor()`


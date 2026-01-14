# server/core/command/commands/utility/git/UpdateAssetsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/git/UpdateAssetsCommand.java`

## Types

### class `UpdateAssetsCommand`

```java
public class UpdateAssetsCommand extends AbstractCommandCollection /* */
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
- `Path relative`
- `Path script`

#### Methods / Constructors

- **ctor** `catch(InterruptedException e)`
- **ctor** `catch(IOException e)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **method** `String[] getCommand(@Nonnull Path param1Path)`  
  _abstract_
- **ctor** `getCommand(gitPath)`
- **method** `String[] getCommand(@Nonnull Path gitPath)`  
  _protected_
- **method** `String[] getCommand(@Nonnull Path gitPath)`  
  _protected_
- **method** `String[] getCommand(@Nonnull Path gitPath)`  
  _protected_
- **ctor** `getHytaleAssetsPath()`
- **ctor** `if(gitPath == null)`
- **ctor** `interrupt()`
- **ctor** `relativize(script)`
- **ctor** `resolve("../../updateAssets.sh")`
- **ctor** `start()`
- **ctor** `super("assets", "server.commands.update.assets.desc")`
- **ctor** `super(name, description)`
- **ctor** `super("status", "server.commands.update.assets.status.desc")`
- **ctor** `super("reset", "server.commands.update.assets.reset.desc")`
- **ctor** `super("pull", "server.commands.update.assets.pull.desc")`
- **method** `public UpdateAssetsCommand()`
- **method** `protected UpdateAssetsGitCommand(@Nonnull String name, @Nonnull String description)`
- **method** `public UpdateAssetsPullCommand()`
- **method** `public UpdateAssetsResetCommand()`
- **method** `public UpdateAssetsStatusCommand()`
- **ctor** `waitFor()`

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
- **method** `String[] getCommand(@Nonnull Path param1Path)`  
  _abstract_
- **ctor** `getCommand(gitPath)`
- **ctor** `getHytaleAssetsPath()`
- **ctor** `if(gitPath == null)`
- **ctor** `interrupt()`
- **ctor** `start()`
- **ctor** `super(name, description)`
- **method** `protected UpdateAssetsGitCommand(@Nonnull String name, @Nonnull String description)`
- **ctor** `waitFor()`

### class `UpdateAssetsStatusCommand`

```java
static class UpdateAssetsStatusCommand extends UpdateAssetsGitCommand /* */
```

#### Methods / Constructors

- **method** `String[] getCommand(@Nonnull Path gitPath)`  
  _protected_
- **ctor** `super("status", "server.commands.update.assets.status.desc")`
- **method** `public UpdateAssetsStatusCommand()`

### class `UpdateAssetsResetCommand`

```java
static class UpdateAssetsResetCommand extends UpdateAssetsGitCommand /* */
```

#### Methods / Constructors

- **method** `String[] getCommand(@Nonnull Path gitPath)`  
  _protected_
- **ctor** `super("reset", "server.commands.update.assets.reset.desc")`
- **method** `public UpdateAssetsResetCommand()`

### class `UpdateAssetsPullCommand`

```java
static class UpdateAssetsPullCommand extends UpdateAssetsGitCommand /* */
```

#### Fields

- `Path relative`
- `Path script`

#### Methods / Constructors

- **method** `String[] getCommand(@Nonnull Path gitPath)`  
  _protected_
- **ctor** `relativize(script)`
- **ctor** `resolve("../../updateAssets.sh")`
- **ctor** `super("pull", "server.commands.update.assets.pull.desc")`
- **method** `public UpdateAssetsPullCommand()`


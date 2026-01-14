# server/core/command/commands/utility/git/UpdatePrefabsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/git/UpdatePrefabsCommand.java`

## Types

### class `UpdatePrefabsCommand`

```java
public class UpdatePrefabsCommand extends AbstractCommandCollection /* */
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
- **method** `String[][] getCommands(@Nonnull String param1String)`  
  _abstract_
- **ctor** `getCommands(senderDisplayName)`
- **method** `String[][] getCommands(@Nonnull String senderDisplayName)`  
  _protected_
- **method** `String[][] getCommands(@Nonnull String senderDisplayName)`  
  _protected_
- **method** `String[][] getCommands(@Nonnull String senderDisplayName)`  
  _protected_
- **method** `String[][] getCommands(@Nonnull String senderDisplayName)`  
  _protected_
- **method** `String[][] getCommands(@Nonnull String senderDisplayName)`  
  _protected_
- **ctor** `getDisplayName()`
- **ctor** `getParent(prefabsPath)`
- **ctor** `getServerPrefabsPath()`
- **ctor** `if(gitPath == null)`
- **ctor** `interrupt()`
- **ctor** `start()`
- **ctor** `super("prefabs", "server.commands.update.prefabs.desc")`
- **ctor** `super(name, description)`
- **ctor** `super("status", "server.commands.update.prefabs.status.desc")`
- **ctor** `super("commit", "server.commands.update.prefabs.commit.desc")`
- **ctor** `super("pull", "server.commands.update.prefabs.pull.desc")`
- **ctor** `super("push", "server.commands.update.prefabs.push.desc")`
- **ctor** `super("all", "server.commands.update.prefabs.all.desc")`
- **method** `public UpdatePrefabsAllCommand()`
- **method** `public UpdatePrefabsCommand()`
- **method** `public UpdatePrefabsCommitCommand()`
- **method** `protected UpdatePrefabsGitCommand(@Nonnull String name, @Nonnull String description)`
- **method** `public UpdatePrefabsPullCommand()`
- **method** `public UpdatePrefabsPushCommand()`
- **method** `public UpdatePrefabsStatusCommand()`
- **ctor** `waitFor()`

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
- **method** `String[][] getCommands(@Nonnull String param1String)`  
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

### class `UpdatePrefabsStatusCommand`

```java
static class UpdatePrefabsStatusCommand extends UpdatePrefabsGitCommand /* */
```

#### Methods / Constructors

- **method** `String[][] getCommands(@Nonnull String senderDisplayName)`  
  _protected_
- **ctor** `super("status", "server.commands.update.prefabs.status.desc")`
- **method** `public UpdatePrefabsStatusCommand()`

### class `UpdatePrefabsCommitCommand`

```java
static class UpdatePrefabsCommitCommand extends UpdatePrefabsGitCommand /* */
```

#### Methods / Constructors

- **method** `String[][] getCommands(@Nonnull String senderDisplayName)`  
  _protected_
- **ctor** `super("commit", "server.commands.update.prefabs.commit.desc")`
- **method** `public UpdatePrefabsCommitCommand()`

### class `UpdatePrefabsPullCommand`

```java
static class UpdatePrefabsPullCommand extends UpdatePrefabsGitCommand /* */
```

#### Methods / Constructors

- **method** `String[][] getCommands(@Nonnull String senderDisplayName)`  
  _protected_
- **ctor** `super("pull", "server.commands.update.prefabs.pull.desc")`
- **method** `public UpdatePrefabsPullCommand()`

### class `UpdatePrefabsPushCommand`

```java
static class UpdatePrefabsPushCommand extends UpdatePrefabsGitCommand /* */
```

#### Methods / Constructors

- **method** `String[][] getCommands(@Nonnull String senderDisplayName)`  
  _protected_
- **ctor** `super("push", "server.commands.update.prefabs.push.desc")`
- **method** `public UpdatePrefabsPushCommand()`

### class `UpdatePrefabsAllCommand`

```java
static class UpdatePrefabsAllCommand extends UpdatePrefabsGitCommand /* */
```

#### Methods / Constructors

- **method** `String[][] getCommands(@Nonnull String senderDisplayName)`  
  _protected_
- **ctor** `super("all", "server.commands.update.prefabs.all.desc")`
- **method** `public UpdatePrefabsAllCommand()`


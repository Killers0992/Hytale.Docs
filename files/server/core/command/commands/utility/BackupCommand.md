# server/core/command/commands/utility/BackupCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/BackupCommand.java`

## Types

### class `BackupCommand`

```java
public class BackupCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_BACKUP_COMPLETE`  
  _final_
- `Message MESSAGE_COMMANDS_BACKUP_NOT_CONFIGURED`  
  _final_
- `Message MESSAGE_COMMANDS_BACKUP_STARTING`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_WAIT_FOR_BOOT`  
  _final_

#### Methods / Constructors

- **method** `public BackupCommand()`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_WAIT_FOR_BOOT)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BACKUP_NOT_CONFIGURED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BACKUP_STARTING)`
- **ctor** `super("backup", "server.commands.backup.desc")`
- **ctor** `translation("server.commands.errors.waitForBoot")`
- **ctor** `translation("server.commands.backup.notConfigured")`
- **ctor** `translation("server.commands.backup.starting")`
- **ctor** `translation("server.commands.backup.complete")`


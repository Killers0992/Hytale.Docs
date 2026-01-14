# server/flock/commands/NPCFlockCommand$PlayerLeaveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/commands/NPCFlockCommand$PlayerLeaveCommand.java`

## Types

### class `PlayerLeaveCommand`

```java
public class PlayerLeaveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_NPC_FLOCK_FAILED_LEAVE_FLOCK`  
  _final_
- `Message MESSAGE_COMMANDS_NPC_FLOCK_LEFT_FLOCK`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public PlayerLeaveCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_FLOCK_LEFT_FLOCK)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_FLOCK_FAILED_LEAVE_FLOCK)`
- **ctor** `super("playerleave", "server.commands.npc.flock.playerleave.desc")`
- **ctor** `translation("server.commands.npc.flock.leftFlock")`
- **ctor** `translation("server.commands.npc.flock.failedLeaveFlock")`


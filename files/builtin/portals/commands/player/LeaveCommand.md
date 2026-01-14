# builtin/portals/commands/player/LeaveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/commands/player/LeaveCommand.java`

## Types

### class `LeaveCommand`

```java
public class LeaveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_LEAVE_NOT_IN_PORTAL`  
  _final_
- `Message MESSAGE_COMMANDS_LEAVE_UNCURSED_TEMP`  
  _final_
- `Player playerComponent`
- `PortalWorld portalWorldResource`
- `boolean uncursedAny`

#### Methods / Constructors

- **ctor** `color("#d955ef")`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `if(uncursedAny)`
- **method** `public LeaveCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_LEAVE_NOT_IN_PORTAL)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_LEAVE_UNCURSED_TEMP)`
- **ctor** `super("leave", "server.commands.leave.desc")`
- **ctor** `translation("server.commands.leave.notInPortal")`


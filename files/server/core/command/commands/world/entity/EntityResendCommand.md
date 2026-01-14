# server/core/command/commands/world/entity/EntityResendCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/EntityResendCommand.java`

## Types

### class `EntityResendCommand`

```java
public class EntityResendCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_ENTITY_RESET_NO_ENTITY_VIEWER_COMPONENT`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **method** `public EntityResendCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ENTITY_RESET_NO_ENTITY_VIEWER_COMPONENT)`
- **ctor** `super("resend", "server.commands.entity.resend.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.entity.resend.noEntityViewerComponent")`


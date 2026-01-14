# server/core/command/commands/world/entity/EntityTrackerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/EntityTrackerCommand.java`

## Types

### class `EntityTrackerCommand`

```java
public class EntityTrackerCommand extends AbstractWorldCommand /* */
```

#### Fields

- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `Message MESSAGE_COMMANDS_ENTITY_TRACKER_NO_VIEWER_COMPONENT`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **method** `public EntityTrackerCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `if(entityViewerComponent == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ENTITY_TRACKER_NO_VIEWER_COMPONENT)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("tracker", "server.commands.entity.tracker.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.entity.tracker.noViewerComponent")`


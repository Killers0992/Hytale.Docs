# builtin/teleport/commands/teleport/variant/TeleportOtherToPlayerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/teleport/variant/TeleportOtherToPlayerCommand.java`

## Types

### class `TeleportOtherToPlayerCommand`

```java
public class TeleportOtherToPlayerCommand extends CommandBase
```

#### Fields

- `HeadRotation headRotationComponent`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_OTHER_TO_PLAYER`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `PlayerRef playerToTpRef`
- `Vector3d pos`
- `Vector3f rotation`
- `Ref<EntityStore> sourceRef`
- `Store<EntityStore> sourceStore`
- `World sourceWorld`
- `RequiredArg<PlayerRef> targetPlayerArg`  
  _final_
- `PlayerRef targetPlayerRef`
- `Ref<EntityStore> targetRef`
- `Store<EntityStore> targetStore`
- `World targetWorld`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `clone()`
- **ctor** `clone()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD)`
- **ctor** `super("server.commands.teleport.otherToPlayer.desc")`
- **method** `public TeleportOtherToPlayerCommand()`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.errors.targetNotInWorld")`
- **ctor** `translation("server.commands.teleport.teleportedOtherToPlayer")`


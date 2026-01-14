# builtin/teleport/commands/teleport/variant/TeleportToPlayerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/teleport/variant/TeleportToPlayerCommand.java`

## Types

### class `TeleportToPlayerCommand`

```java
public class TeleportToPlayerCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `HeadRotation headRotationComponent`
- `Message MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_TO_PLAYER`  
  _final_
- `Vector3d pos`
- `Vector3f rotation`
- `Vector3f targetHeadRotation`
- `HeadRotation targetHeadRotationComponent`
- `RequiredArg<PlayerRef> targetPlayerArg`  
  _final_
- `PlayerRef targetPlayerRef`
- `Vector3d targetPosition`
- `Ref<EntityStore> targetRef`
- `Vector3f targetRotation`
- `Store<EntityStore> targetStore`
- `TransformComponent targetTransformComponent`
- `World targetWorld`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_TARGET_NOT_IN_WORLD)`
- **ctor** `super("server.commands.teleport.toPlayer.desc")`
- **method** `public TeleportToPlayerCommand()`
- **ctor** `translation("server.commands.errors.targetNotInWorld")`
- **ctor** `translation("server.commands.teleport.teleportedToPlayer")`


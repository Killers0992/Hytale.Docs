# builtin/teleport/commands/teleport/TeleportHomeCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/teleport/TeleportHomeCommand.java`

## Types

### class `TeleportHomeCommand`

```java
public class TeleportHomeCommand extends AbstractPlayerCommand
```

#### Fields

- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `Transform homeTransform`
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_SELF_HOME`  
  _final_
- `Vector3d position`
- `TeleportHistory teleportHistoryComponent`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `append(world, position, headRotation, "Home")`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_TELEPORTED_SELF_HOME)`
- **ctor** `super("home", "server.commands.home.desc")`
- **method** `public TeleportHomeCommand()`
- **ctor** `translation("server.commands.teleport.teleportedSelfHome")`


# builtin/teleport/commands/warp/WarpSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/warp/WarpSetCommand.java`

## Types

### class `WarpSetCommand`

```java
public class WarpSetCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_NOT_LOADED`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_RESERVED_KEYWORD`  
  _final_
- `RequiredArg<String> nameArg`  
  _final_
- `String newId`
- `Warp newWarp`
- `TeleportPlugin plugin`
- `Vector3d position`
- `Vector3f rotation`
- `TransformComponent transformComponent`
- `Warp> warps`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get()`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `getRotation()`
- **ctor** `getWarps()`
- **ctor** `saveWarps()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_WARP_NOT_LOADED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_WARP_RESERVED_KEYWORD)`
- **ctor** `super("set", "server.commands.warp.set.desc")`
- **ctor** `toLowerCase()`
- **ctor** `translation("server.commands.teleport.warp.notLoaded")`
- **ctor** `translation("server.commands.teleport.warp.reservedKeyword")`
- **method** `public WarpSetCommand()`


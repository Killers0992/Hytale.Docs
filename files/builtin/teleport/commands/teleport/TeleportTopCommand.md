# builtin/teleport/commands/teleport/TeleportTopCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/teleport/TeleportTopCommand.java`

## Types

### class `TeleportTopCommand`

```java
public class TeleportTopCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `int height`
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_TO_TOP`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TOP_CHUNK_NOT_LOADED_AT_POS`  
  _final_
- `Vector3d position`
- `String TELEPORT_HISTORY_KEY`  
  _final_
- `TransformComponent transformComponent`
- `WorldChunk worldChunk`

#### Methods / Constructors

- **ctor** `clone()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPosition()`
- **ctor** `if(worldChunk == null)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_TOP_CHUNK_NOT_LOADED_AT_POS)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_TELEPORTED_TO_TOP)`
- **ctor** `super("top", "server.commands.top.desc")`
- **method** `public TeleportTopCommand()`
- **ctor** `translation("server.commands.teleport.top.chunkNotLoadedAtPos")`
- **ctor** `translation("server.commands.teleport.teleportedToTop")`


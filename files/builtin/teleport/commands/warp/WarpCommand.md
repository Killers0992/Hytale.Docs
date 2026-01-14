# builtin/teleport/commands/warp/WarpCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/warp/WarpCommand.java`

## Types

### class `WarpCommand`

```java
public class WarpCommand extends AbstractCommandCollection
```

#### Fields

- `HeadRotation headRotationComponent`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_NOT_LOADED`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_UNKNOWN_WARP`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_WARPED_TO`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WARP_WORLD_NAME_FOR_WARP_NOT_FOUND`  
  _final_
- `Vector3f playerHeadRotation`
- `Vector3d playerPosition`
- `Warp targetWarp`
- `Teleport teleport`
- `TransformComponent transformComponent`
- `World world`
- `String worldName`

#### Methods / Constructors

- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `getWorld()`
- **ctor** `getWorld(worldName)`
- **ctor** `if(targetWarp == null)`
- **ctor** `if(world == null || teleport == null)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_WARP_NOT_LOADED)`
- **ctor** `super("warp", "server.commands.warp.desc")`
- **ctor** `toTeleport()`
- **ctor** `translation("server.commands.teleport.warp.notLoaded")`
- **ctor** `translation("server.commands.teleport.warp.unknownWarp")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.teleport.warp.worldNameForWarpNotFound")`
- **ctor** `translation("server.commands.teleport.warp.warpedTo")`
- **method** `void tryGo(@Nonnull CommandContext context, @Nonnull String warp, @Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store)`  
  _static_
- **method** `public WarpCommand()`


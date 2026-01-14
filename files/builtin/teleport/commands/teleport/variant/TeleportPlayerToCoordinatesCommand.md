# builtin/teleport/commands/teleport/variant/TeleportPlayerToCoordinatesCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/teleport/variant/TeleportPlayerToCoordinatesCommand.java`

## Types

### class `TeleportPlayerToCoordinatesCommand`

```java
public class TeleportPlayerToCoordinatesCommand extends CommandBase
```

#### Fields

- `float displayPitch`
- `float displayRoll`
- `float displayYaw`
- `boolean hasRotation`
- `HeadRotation headRotationComponent`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_TO_COORDINATES`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_TO_COORDINATES_WITH_LOOK`  
  _final_
- `float pitch`
- `OptionalArg<RelativeFloat> pitchArg`  
  _final_
- `Player player`
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Vector3f previousBodyRotation`
- `Vector3f previousHeadRotation`
- `Vector3d previousPos`
- `Ref<EntityStore> ref`
- `Coord relX`
- `Coord relY`
- `Coord relZ`
- `float roll`
- `OptionalArg<RelativeFloat> rollArg`  
  _final_
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World targetWorld`
- `Teleport teleport`
- `TransformComponent transformComponent`
- `double x`
- `RequiredArg<Coord> xArg`  
  _final_
- `double y`
- `RequiredArg<Coord> yArg`  
  _final_
- `float yaw`
- `OptionalArg<RelativeFloat> yawArg`  
  _final_
- `double z`
- `RequiredArg<Coord> zArg`  
  _final_

#### Methods / Constructors

- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(player != null)`
- **ctor** `if(hasRotation)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("server.commands.teleport.toCoordinates.desc")`
- **method** `public TeleportPlayerToCoordinatesCommand()`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.teleport.teleportedToCoordinatesWithLook")`
- **ctor** `translation("server.commands.teleport.teleportedToCoordinates")`


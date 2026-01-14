# builtin/teleport/commands/teleport/TeleportAllCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/teleport/TeleportAllCommand.java`

## Types

### class `TeleportAllCommand`

```java
public class TeleportAllCommand extends CommandBase
```

#### Fields

- `double baseX`
- `double baseY`
- `double baseZ`
- `float displayPitch`
- `float displayPitch`
- `float displayRoll`
- `float displayRoll`
- `float displayYaw`
- `float displayYaw`
- `boolean hasRotation`
- `HeadRotation headRotationComponent`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_OR_ARG`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORT_EVERYONE`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORT_EVERYONE_WITH_LOOK`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_TO_COORDINATES_NOTIFICATION`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_WITH_LOOK_NOTIFICATION`  
  _final_
- `float pitch`
- `OptionalArg<RelativeFloat> pitchArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Collection<PlayerRef> playersToTeleport`
- `Vector3d pos`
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
- `Ref<EntityStore> senderRef`
- `Ref<EntityStore> senderRef`
- `Store<EntityStore> senderStore`
- `World senderWorld`
- `Store<EntityStore> store`
- `World targetWorld`
- `Teleport teleport`
- `TeleportHistory teleportHistoryComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `OptionalArg<World> worldArg`  
  _final_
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
- **ctor** `for(PlayerRef playerRef : playersToTeleport)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getPlayerRefs()`
- **ctor** `getPosition()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **ctor** `if(senderWorld == targetWorld)`
- **ctor** `if(transformComponent != null)`
- **ctor** `if(hasRotation)`
- **ctor** `if(hasRotation)`
- **ctor** `resolveXZ(baseX)`
- **ctor** `resolveXZ(baseZ)`
- **ctor** `resolveYAtWorldCoords(baseY, targetWorld, x, z)`
- **ctor** `senderAsPlayerRef()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `setPermissionGroup(null)`
- **ctor** `super("all", "server.commands.tpall.desc")`
- **method** `public TeleportAllCommand()`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.errors.playerOrArg")`
- **ctor** `translation("server.commands.teleport.teleportedWithLookNotification")`
- **ctor** `translation("server.commands.teleport.teleportedToCoordinatesNotification")`
- **ctor** `translation("server.commands.teleport.teleportEveryoneWithLook")`
- **ctor** `translation("server.commands.teleport.teleportEveryone")`


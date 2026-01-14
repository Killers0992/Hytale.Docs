# builtin/teleport/commands/teleport/variant/TeleportToCoordinatesCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/teleport/variant/TeleportToCoordinatesCommand.java`

## Types

### class `TeleportToCoordinatesCommand`

```java
public class TeleportToCoordinatesCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `float displayPitch`
- `float displayRoll`
- `float displayYaw`
- `boolean hasRotation`
- `HeadRotation headRotationComponent`
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_TO_COORDINATES`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_TO_COORDINATES_WITH_LOOK`  
  _final_
- `float pitch`
- `OptionalArg<RelativeFloat> pitchArg`  
  _final_
- `Vector3f previousBodyRotation`
- `Vector3f previousHeadRotation`
- `Vector3d previousPos`
- `Coord relX`
- `Coord relY`
- `Coord relZ`
- `float roll`
- `OptionalArg<RelativeFloat> rollArg`  
  _final_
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
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `if(hasRotation)`
- **ctor** `super("server.commands.teleport.toCoordinates.desc")`
- **method** `public TeleportToCoordinatesCommand()`
- **ctor** `translation("server.commands.teleport.teleportedToCoordinatesWithLook")`
- **ctor** `translation("server.commands.teleport.teleportedToCoordinates")`


# server/core/command/system/arguments/types/RelativeDoublePosition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/RelativeDoublePosition.java`

## Types

### class `RelativeDoublePosition`

```java
public class RelativeDoublePosition
```

#### Fields

- `Vector3d basePosition`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_RELATIVE_POSITION_ARG`  
  _final_
- `boolean relative`
- `double relX`
- `double relY`
- `double relZ`
- `Ref<EntityStore> senderPlayerRef`
- `TransformComponent transformComponent`
- `Coord x`  
  _final_
- `Coord y`  
  _final_
- `Coord z`  
  _final_

#### Methods / Constructors

- **method** `new GeneralCommandException(MESSAGE_COMMANDS_ERRORS_RELATIVE_POSITION_ARG)`
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `getPosition()`
- **method** `Vector3d getRelativePosition(@Nonnull Vector3d base, @Nonnull World world)`  
  _public_
- **method** `Vector3d getRelativePosition(@Nonnull CommandContext context, @Nonnull World world, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return getRelativePosition(basePosition, world)`
- **ctor** `if(relative)`
- **ctor** `isRelative()`
- **method** `boolean isRelative()`  
  _public_
- **method** `public RelativeDoublePosition(@Nonnull Coord x, @Nonnull Coord y, @Nonnull Coord z)`
- **ctor** `resolveXZ(base.x)`
- **ctor** `resolveXZ(base.z)`
- **ctor** `resolveYAtWorldCoords(base.y, world, relX, relZ)`
- **ctor** `senderAsPlayerRef()`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.errors.relativePositionArg")`
- **method** `new Vector3d(relX, relY, relZ)`


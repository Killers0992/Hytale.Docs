# server/core/command/system/arguments/types/RelativeIntPosition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/RelativeIntPosition.java`

## Types

### class `RelativeIntPosition`

```java
public class RelativeIntPosition
```

#### Fields

- `Vector3d base`
- `Vector3d base`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_RELATIVE_POSITION_ARG`  
  _final_
- `Ref<EntityStore> playerRef`
- `boolean relative`
- `int relX`
- `int relY`
- `int relZ`
- `TransformComponent transformComponent`
- `World world`
- `World world`
- `IntCoord x`  
  _final_
- `IntCoord y`  
  _final_
- `IntCoord z`  
  _final_

#### Methods / Constructors

- **method** `new GeneralCommandException(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_ERRORS_RELATIVE_POSITION_ARG)`
- **method** `Vector3i getBlockPosition(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `Vector3i getBlockPosition(@Nonnull CommandContext context, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return getBlockPosition(playerRef, componentAccessor)`
- **method** `Vector3i getBlockPosition(@Nonnull Vector3d base, @Nonnull ChunkStore chunkStore)`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(playerRef != null)`
- **ctor** `if(relative)`
- **ctor** `isRelative()`
- **method** `boolean isRelative()`  
  _public_
- **method** `public RelativeIntPosition(@Nonnull IntCoord x, @Nonnull IntCoord y, @Nonnull IntCoord z)`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.errors.relativePositionArg")`
- **method** `new Vector3i(relX, relY, relZ)`


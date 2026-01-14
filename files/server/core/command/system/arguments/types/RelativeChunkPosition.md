# server/core/command/system/arguments/types/RelativeChunkPosition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/RelativeChunkPosition.java`

## Types

### class `RelativeChunkPosition`

```java
public class RelativeChunkPosition
```

#### Fields

- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_WORLD_UNPSPECIFIED`  
  _final_
- `Ref<EntityStore> playerRef`
- `int relX`
- `int relZ`
- `TransformComponent transformComponent`
- `IntCoord x`  
  _final_
- `IntCoord z`  
  _final_

#### Methods / Constructors

- **method** `new GeneralCommandException(MESSAGE_COMMANDS_ERRORS_WORLD_UNPSPECIFIED)`
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **method** `Vector2i getChunkPosition(@Nonnull CommandContext context, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `Vector2i getChunkPosition(@Nonnull Vector3d base)`  
  _public_
- **ctor** `if(playerRef == null)`
- **method** `boolean isRelative()`  
  _public_
- **method** `public RelativeChunkPosition(@Nonnull IntCoord x, @Nonnull IntCoord z)`
- **ctor** `senderAsPlayerRef()`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.errors.worldUnspecified")`
- **method** `new Vector2i(relX, relZ)`


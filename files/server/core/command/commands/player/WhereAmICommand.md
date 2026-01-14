# server/core/command/commands/player/WhereAmICommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/WhereAmICommand.java`

## Types

### class `WhereAmICommand`

```java
public class WhereAmICommand extends AbstractPlayerCommand
```

#### Fields

- `Axis axis`
- `Vector3i axisDirection`
- `long chunkIndex`
- `int chunkX`
- `int chunkY`
- `int chunkZ`
- `Vector3d direction`
- `String headerKey`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `Message message`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_WHERE_AM_I_CHUNK_NOT_LOADED`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `WorldChunk playerChunk`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Vector3d position`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `TransformComponent transformComponent`
- `World world`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getAxis()`
- **ctor** `getAxisDirection()`
- **ctor** `getChunkIfInMemory(chunkIndex)`
- **ctor** `getDirection()`
- **ctor** `getPosition()`
- **ctor** `getReference()`
- **ctor** `getRotation()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerChunk == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `indexChunk(chunkX, chunkZ)`
- **ctor** `insert(MESSAGE_COMMANDS_WHERE_AM_I_CHUNK_NOT_LOADED)`
- **method** `void sendLocationInfo(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull World world, @Nullable String targetUsername)`  
  _static_
- **ctor** `sendMessage(message)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("whereami", "server.commands.whereami.desc")`
- **ctor** `super("server.commands.whereami.other.desc")`
- **ctor** `translation("server.commands.whereami.chunkNotLoaded")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **method** `public WhereAmICommand()`
- **ctor** `WhereAmIOtherCommand()`

### class `WhereAmIOtherCommand`

```java
static class WhereAmIOtherCommand extends CommandBase /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World world`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("server.commands.whereami.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `WhereAmIOtherCommand()`


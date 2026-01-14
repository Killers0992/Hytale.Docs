# builtin/teleport/commands/teleport/TeleportWorldCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/teleport/TeleportWorldCommand.java`

## Types

### class `TeleportWorldCommand`

```java
public class TeleportWorldCommand extends AbstractPlayerCommand
```

#### Fields

- `HeadRotation headRotationComponent`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_TO_WORLD`  
  _final_
- `Message MESSAGE_WORLD_NOT_FOUND`  
  _final_
- `Message MESSAGE_WORLD_SPAWN_NOT_SET`  
  _final_
- `Vector3d previousPos`
- `Vector3f previousRotation`
- `Transform spawnPoint`
- `Vector3d spawnPos`
- `World targetWorld`
- `TeleportHistory teleportHistoryComponent`
- `TransformComponent transformComponent`
- `String worldName`
- `RequiredArg<String> worldNameArg`  
  _final_

#### Methods / Constructors

- **ctor** `clone()`
- **ctor** `clone()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getPosition()`
- **ctor** `getWorld(worldName)`
- **ctor** `if(targetWorld == null)`
- **ctor** `if(spawnPoint == null)`
- **ctor** `if(transformComponent != null && headRotationComponent != null)`
- **ctor** `setPermissionGroup(null)`
- **ctor** `super("world", "server.commands.worldport.desc")`
- **method** `public TeleportWorldCommand()`
- **ctor** `translation("server.world.notFound")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.world.spawn.notSet")`
- **ctor** `translation("server.commands.teleport.teleportedToWorld")`


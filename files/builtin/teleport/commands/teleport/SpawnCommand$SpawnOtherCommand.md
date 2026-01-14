# builtin/teleport/commands/teleport/SpawnCommand$SpawnOtherCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/teleport/SpawnCommand$SpawnOtherCommand.java`

## Types

### class `SpawnOtherCommand`

```java
class SpawnOtherCommand extends CommandBase /* */
```

#### Fields

- `HeadRotation headRotationComponent`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Vector3d position`
- `Vector3f previousBodyRotation`
- `Vector3d previousPos`
- `Vector3f previousRotation`
- `Ref<EntityStore> ref`
- `Transform spawn`
- `OptionalArg<Integer> spawnIndexArg`  
  _final_
- `Vector3f spawnRotation`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `Teleport teleport`
- `TeleportHistory teleportHistoryComponent`
- `TransformComponent transformComponent`
- `World world`

#### Methods / Constructors

- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getPosition()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `resolveSpawn(context, world, targetPlayerRef, this.spawnIndexArg)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `SpawnOtherCommand()`
- **ctor** `super("server.commands.spawn.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `withHeadRotation(spawnRotation)`


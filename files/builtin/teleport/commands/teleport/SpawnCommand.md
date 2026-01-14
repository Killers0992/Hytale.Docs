# builtin/teleport/commands/teleport/SpawnCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/teleport/SpawnCommand.java`

## Types

### class `SpawnCommand`

```java
public class SpawnCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `HeadRotation headRotationComponent`
- `HeadRotation headRotationComponent`
- `int maxIndex`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Vector3d position`
- `Vector3d position`
- `Vector3f previousBodyRotation`
- `Vector3f previousBodyRotation`
- `Vector3d previousPos`
- `Vector3d previousPos`
- `Vector3f previousRotation`
- `Vector3f previousRotation`
- `Ref<EntityStore> ref`
- `Transform spawn`
- `Transform spawn`
- `int spawnIndex`
- `OptionalArg<Integer> spawnIndexArg`  
  _final_
- `OptionalArg<Integer> spawnIndexArg`  
  _final_
- `Transform[] spawnPoints`
- `ISpawnProvider spawnProvider`
- `Vector3f spawnRotation`
- `Vector3f spawnRotation`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `Teleport teleport`
- `Teleport teleport`
- `TeleportHistory teleportHistoryComponent`
- `TeleportHistory teleportHistoryComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `World world`

#### Methods / Constructors

- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getReference()`
- **ctor** `getSpawnPoints()`
- **ctor** `getSpawnProvider()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(spawnIndex < 0 || spawnIndex >= spawnPoints.length)`
- **ctor** `if(playerComponent == null)`
- **ctor** `intValue()`
- **ctor** `resolveSpawn(context, world, playerRef, this.spawnIndexArg)`
- **method** `Transform resolveSpawn(@Nonnull CommandContext context, @Nonnull World world, @Nonnull PlayerRef playerRef, @Nonnull OptionalArg<Integer> spawnIndexArg)`  
  _static_
- **ctor** `resolveSpawn(context, world, targetPlayerRef, this.spawnIndexArg)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **method** `public SpawnCommand()`
- **ctor** `SpawnOtherCommand()`
- **ctor** `super("spawn", "server.commands.spawn.desc")`
- **ctor** `super("server.commands.spawn.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `withHeadRotation(spawnRotation)`
- **ctor** `withHeadRotation(spawnRotation)`

### class `SpawnOtherCommand`

```java
static class SpawnOtherCommand extends CommandBase /* */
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


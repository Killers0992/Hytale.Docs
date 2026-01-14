# builtin/buildertools/commands/MoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/MoveCommand.java`

## Types

### class `MoveCommand`

```java
public class MoveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<RelativeDirection> directionArg`  
  _final_
- `Vector3i directionVector`
- `RequiredArg<Integer> distanceArg`  
  _final_
- `RequiredArg<Integer> distanceArg`  
  _final_
- `FlagArg emptyFlag`  
  _final_
- `FlagArg emptyFlag`  
  _final_
- `FlagArg emptyFlag`  
  _final_
- `FlagArg entitiesFlag`  
  _final_
- `FlagArg entitiesFlag`  
  _final_
- `FlagArg entitiesFlag`  
  _final_
- `HeadRotation headRotationComponent`
- `Player playerComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeMove(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nullable RelativeDirection direction, int distance, boolean empty, boolean entities)`  
  _static_
- **method** `public MoveCommand()`
- **method** `public MoveWithDirectionAndDistanceCommand()`
- **method** `public MoveWithDistanceCommand()`
- **ctor** `scale(distance)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("move", "server.commands.move.desc")`
- **ctor** `super("server.commands.move.desc")`
- **ctor** `super("server.commands.move.desc")`
- **ctor** `withFlagArg("empty", "server.commands.move.empty.desc")`
- **ctor** `withFlagArg("entities", "server.commands.move.entities.desc")`
- **ctor** `withFlagArg("empty", "server.commands.move.empty.desc")`
- **ctor** `withFlagArg("entities", "server.commands.move.entities.desc")`
- **ctor** `withFlagArg("empty", "server.commands.move.empty.desc")`
- **ctor** `withFlagArg("entities", "server.commands.move.entities.desc")`

### class `MoveWithDistanceCommand`

```java
static class MoveWithDistanceCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<Integer> distanceArg`  
  _final_
- `FlagArg emptyFlag`  
  _final_
- `FlagArg entitiesFlag`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public MoveWithDistanceCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("server.commands.move.desc")`
- **ctor** `withFlagArg("empty", "server.commands.move.empty.desc")`
- **ctor** `withFlagArg("entities", "server.commands.move.entities.desc")`

### class `MoveWithDirectionAndDistanceCommand`

```java
static class MoveWithDirectionAndDistanceCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<RelativeDirection> directionArg`  
  _final_
- `RequiredArg<Integer> distanceArg`  
  _final_
- `FlagArg emptyFlag`  
  _final_
- `FlagArg entitiesFlag`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public MoveWithDirectionAndDistanceCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("server.commands.move.desc")`
- **ctor** `withFlagArg("empty", "server.commands.move.empty.desc")`
- **ctor** `withFlagArg("entities", "server.commands.move.entities.desc")`


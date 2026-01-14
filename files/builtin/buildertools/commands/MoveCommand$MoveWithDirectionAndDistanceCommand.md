# builtin/buildertools/commands/MoveCommand$MoveWithDirectionAndDistanceCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/MoveCommand$MoveWithDirectionAndDistanceCommand.java`

## Types

### class `MoveWithDirectionAndDistanceCommand`

```java
class MoveWithDirectionAndDistanceCommand extends AbstractPlayerCommand /* */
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


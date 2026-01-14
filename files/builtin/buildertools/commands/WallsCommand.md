# builtin/buildertools/commands/WallsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/WallsCommand.java`

## Types

### class `WallsCommand`

```java
public class WallsCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Boolean floor`
- `FlagArg floorArg`  
  _final_
- `BlockPattern pattern`
- `RequiredArg<BlockPattern> patternArg`  
  _final_
- `Boolean perimeter`
- `FlagArg perimeterArg`  
  _final_
- `Player playerComponent`
- `Boolean roof`
- `FlagArg roofArg`  
  _final_
- `DefaultArg<Integer> thicknessArg`  
  _final_

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "bottom" })`
- **ctor** `addAliases(new String[] { "ceiling", "top" })`
- **ctor** `addAliases(new String[] { "all" })`
- **ctor** `addAliases(new String[] { "walls", "side", "sides" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("wall", "server.commands.walls.desc")`
- **method** `public WallsCommand()`
- **ctor** `withRequiredArg("pattern", "server.commands.walls.blockType.desc", ArgTypes.BLOCK_PATTERN)`


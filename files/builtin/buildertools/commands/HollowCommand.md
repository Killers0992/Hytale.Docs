# builtin/buildertools/commands/HollowCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/HollowCommand.java`

## Types

### class `HollowCommand`

```java
public class HollowCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `DefaultArg<String> blockTypeArg`  
  _final_
- `int blockTypeIndex`
- `Boolean floor`
- `FlagArg floorArg`  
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
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **method** `public HollowCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("hollow", "server.commands.hollow.desc")`


# builtin/path/commands/PrefabPathAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/PrefabPathAddCommand.java`

## Types

### class `PrefabPathAddCommand`

```java
public class PrefabPathAddCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `DefaultArg<Integer> indexArg`  
  _final_
- `Message MESSAGE_COMMANDS_NPC_PATH_ADD_NO_ACTIVE_PATH`  
  _final_
- `DefaultArg<Float> observationAngleArg`  
  _final_
- `Float obsvAngle`
- `IPrefabPath parentPath`
- `UUID path`
- `Double pauseTime`
- `DefaultArg<Double> pauseTimeArg`  
  _final_
- `Player playerComponent`
- `short targetIndex`
- `WorldPathData worldPathData`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_NPC_PATH_ADD_NO_ACTIVE_PATH)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getActivePrefabPath()`
- **ctor** `getPrefabPath(0, path, false)`
- **ctor** `if(path == null)`
- **method** `public PrefabPathAddCommand()`
- **ctor** `shortValue()`
- **ctor** `super("add", "server.commands.npcpath.add.desc")`
- **ctor** `translation("server.commands.npcpath.add.noActivePath")`


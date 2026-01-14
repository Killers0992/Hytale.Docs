# builtin/path/commands/PrefabPathNewCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/PrefabPathNewCommand.java`

## Types

### class `PrefabPathNewCommand`

```java
public class PrefabPathNewCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `DefaultArg<Float> observationAngleArg`  
  _final_
- `Float obsvAngle`
- `String pathName`
- `RequiredArg<String> pathNameArg`  
  _final_
- `Double pauseTime`
- `DefaultArg<Double> pauseTimeArg`  
  _final_
- `Player playerComponent`
- `UUID uuid`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **method** `public PrefabPathNewCommand()`
- **ctor** `randomUUID()`
- **ctor** `setActivePrefabPath(uuid)`
- **ctor** `super("new", "server.commands.npcpath.new.desc")`


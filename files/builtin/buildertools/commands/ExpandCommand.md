# builtin/buildertools/commands/ExpandCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/ExpandCommand.java`

## Types

### class `ExpandCommand`

```java
public class ExpandCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `OptionalArg<Axis> axisArg`  
  _final_
- `Vector3i direction`
- `Integer distance`
- `DefaultArg<Integer> distanceArg`  
  _final_
- `HeadRotation headRotationComponent`
- `Player playerComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public ExpandCommand()`
- **ctor** `get(context)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("expand", "server.commands.expand.desc")`


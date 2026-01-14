# builtin/buildertools/commands/ShiftCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/ShiftCommand.java`

## Types

### class `ShiftCommand`

```java
public class ShiftCommand extends AbstractPlayerCommand /* */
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
- **ctor** `get(context)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **method** `public ShiftCommand()`
- **ctor** `super("shift", "server.commands.shift.desc")`


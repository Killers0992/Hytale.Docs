# builtin/buildertools/commands/FlipCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/FlipCommand.java`

## Types

### class `FlipCommand`

```java
public class FlipCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Axis axis`
- `RequiredArg<RelativeDirection> directionArg`  
  _final_
- `HeadRotation headRotationComponent`
- `Player playerComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeFlip(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nullable RelativeDirection direction)`  
  _static_
- **method** `public FlipCommand()`
- **method** `public FlipWithDirectionCommand()`
- **ctor** `getAxis()`
- **ctor** `if(headRotationComponent == null)`
- **ctor** `if(direction != null)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("flip", "server.commands.flip.desc")`
- **ctor** `super("server.commands.flip.desc")`
- **ctor** `toAxis(direction, headRotationComponent)`

### class `FlipWithDirectionCommand`

```java
static class FlipWithDirectionCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<RelativeDirection> directionArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public FlipWithDirectionCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("server.commands.flip.desc")`


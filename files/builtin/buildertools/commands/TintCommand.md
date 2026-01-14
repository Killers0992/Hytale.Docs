# builtin/buildertools/commands/TintCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/TintCommand.java`

## Types

### class `TintCommand`

```java
public class TintCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `String color`
- `RequiredArg<String> colorArg`  
  _final_
- `int colorI`
- `Player playerComponent`

#### Methods / Constructors

- **ctor** `catch(NumberFormatException e)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `parseInt(color)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("tint", "server.commands.tint.desc")`
- **method** `public TintCommand()`


# builtin/buildertools/scriptedbrushes/commands/BrushConfigClearCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/commands/BrushConfigClearCommand.java`

## Types

### class `BrushConfigClearCommand`

```java
public class BrushConfigClearCommand extends AbstractPlayerCommand
```

#### Fields

- `BrushConfigCommandExecutor brushConfigCommandExecutor`
- `Message MESSAGE_COMMANDS_BRUSH_CONFIG_CANNOT_USE_COMMAND_DURING_EXEC`  
  _final_
- `Message MESSAGE_COMMANDS_BRUSH_CONFIG_CLEARED`  
  _final_
- `UUID playerUUID`
- `PrototypePlayerBuilderToolSettings prototypeSettings`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "disable" })`
- **method** `public BrushConfigClearCommand()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getBrushConfigCommandExecutor()`
- **ctor** `getOrCreatePrototypeSettings(playerUUID)`
- **ctor** `getUuid()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BRUSH_CONFIG_CANNOT_USE_COMMAND_DURING_EXEC)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BRUSH_CONFIG_CLEARED)`
- **ctor** `setUsePrototypeBrushConfigurations(false)`
- **ctor** `super("clear", "Clear your brush config and disable it")`
- **ctor** `translation("server.commands.brushConfig.cannotUseCommandDuringExec")`
- **ctor** `translation("server.commands.brushConfig.cleared")`


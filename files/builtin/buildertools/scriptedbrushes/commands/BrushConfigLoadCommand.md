# builtin/buildertools/scriptedbrushes/commands/BrushConfigLoadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/commands/BrushConfigLoadCommand.java`

## Types

### class `BrushConfigLoadCommand`

```java
public class BrushConfigLoadCommand extends AbstractPlayerCommand
```

#### Fields

- `ScriptedBrushAsset brushAssetArg`
- `BrushConfig brushConfig`
- `BrushConfig brushConfig`
- `BrushConfigCommandExecutor brushConfigCommandExecutor`
- `RequiredArg<ScriptedBrushAsset> brushNameArg`  
  _final_
- `Message MESSAGE_COMMANDS_BRUSH_CONFIG_CANNOT_USE_COMMAND_DURING_EXEC`  
  _final_
- `Message MESSAGE_COMMANDS_BRUSH_CONFIG_CANNOT_USE_COMMAND_DURING_EXEC`  
  _final_
- `Message MESSAGE_COMMANDS_BRUSH_CONFIG_LOADED`  
  _final_
- `Player playerComponent`
- `UUID playerUUID`
- `UUID playerUUID`
- `PrototypePlayerBuilderToolSettings prototypeSettings`
- `PrototypePlayerBuilderToolSettings prototypeSettings`

#### Methods / Constructors

- **method** `public BrushConfigLoadCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getBrushConfig()`
- **ctor** `getBrushConfig()`
- **ctor** `getBrushConfigCommandExecutor()`
- **ctor** `getOrCreatePrototypeSettings(playerUUID)`
- **ctor** `getOrCreatePrototypeSettings(playerUUID)`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **method** `public LoadByNameCommand()`
- **ctor** `loadIntoExecutor(brushConfigCommandExecutor)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BRUSH_CONFIG_CANNOT_USE_COMMAND_DURING_EXEC)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BRUSH_CONFIG_CANNOT_USE_COMMAND_DURING_EXEC)`
- **ctor** `setUsePrototypeBrushConfigurations(true)`
- **ctor** `super("load", "Load a scripted brush by name, or open the brush picker UI if no name is provided")`
- **ctor** `super("Load a scripted brush by name")`
- **ctor** `translation("server.commands.brushConfig.cannotUseCommandDuringExec")`
- **ctor** `translation("server.commands.brushConfig.loaded")`
- **ctor** `translation("server.commands.brushConfig.cannotUseCommandDuringExec")`

### class `LoadByNameCommand`

```java
static class LoadByNameCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `ScriptedBrushAsset brushAssetArg`
- `BrushConfig brushConfig`
- `BrushConfigCommandExecutor brushConfigCommandExecutor`
- `RequiredArg<ScriptedBrushAsset> brushNameArg`  
  _final_
- `Message MESSAGE_COMMANDS_BRUSH_CONFIG_CANNOT_USE_COMMAND_DURING_EXEC`  
  _final_
- `Message MESSAGE_COMMANDS_BRUSH_CONFIG_LOADED`  
  _final_
- `UUID playerUUID`
- `PrototypePlayerBuilderToolSettings prototypeSettings`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getBrushConfig()`
- **ctor** `getBrushConfigCommandExecutor()`
- **ctor** `getOrCreatePrototypeSettings(playerUUID)`
- **ctor** `getUuid()`
- **method** `public LoadByNameCommand()`
- **ctor** `loadIntoExecutor(brushConfigCommandExecutor)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_BRUSH_CONFIG_CANNOT_USE_COMMAND_DURING_EXEC)`
- **ctor** `setUsePrototypeBrushConfigurations(true)`
- **ctor** `super("Load a scripted brush by name")`
- **ctor** `translation("server.commands.brushConfig.loaded")`
- **ctor** `translation("server.commands.brushConfig.cannotUseCommandDuringExec")`


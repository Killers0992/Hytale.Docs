# server/core/plugin/commands/PluginCommand$PluginReloadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/plugin/commands/PluginCommand$PluginReloadCommand.java`

## Types

### class `PluginReloadCommand`

```java
class PluginReloadCommand extends CommandBase /* */
```

#### Fields

- `PluginIdentifier identifier`
- `PluginManager module`
- `PluginBase plugin`
- `RequiredArg<PluginIdentifier> pluginNameArg`  
  _final_

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "r" })`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get()`
- **ctor** `get(context)`
- **ctor** `getPlugin(identifier)`
- **ctor** `if(plugin != null)`
- **method** `public PluginReloadCommand()`
- **ctor** `super("reload", "server.commands.plugin.reload.desc")`


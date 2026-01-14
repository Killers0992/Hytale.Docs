# server/core/plugin/commands/PluginCommand$PluginUnloadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/plugin/commands/PluginCommand$PluginUnloadCommand.java`

## Types

### class `PluginUnloadCommand`

```java
class PluginUnloadCommand extends CommandBase /* */
```

#### Fields

- `FlagArg bootFlag`  
  _final_
- `PluginIdentifier identifier`
- `PluginManager module`
- `boolean onlyBootList`
- `PluginBase plugin`
- `RequiredArg<PluginIdentifier> pluginNameArg`  
  _final_
- `HytaleServerConfig serverConfig`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "u" })`
- **ctor** `booleanValue()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get()`
- **ctor** `get(context)`
- **ctor** `getConfig()`
- **ctor** `getPlugin(identifier)`
- **ctor** `if(identifier != null)`
- **ctor** `if(plugin != null)`
- **ctor** `join()`
- **method** `public PluginUnloadCommand()`
- **ctor** `setBoot(serverConfig, identifier, false)`
- **ctor** `super("unload", "server.commands.plugin.unload.desc")`
- **ctor** `withFlagArg("boot", "server.commands.plugin.unload.boot.desc")`


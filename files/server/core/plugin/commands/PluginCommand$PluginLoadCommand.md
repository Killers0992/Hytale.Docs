# server/core/plugin/commands/PluginCommand$PluginLoadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/plugin/commands/PluginCommand$PluginLoadCommand.java`

## Types

### class `PluginLoadCommand`

```java
class PluginLoadCommand extends CommandBase /* */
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

- **ctor** `addAliases(new String[] { "l" })`
- **ctor** `booleanValue()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get()`
- **ctor** `get(context)`
- **ctor** `getConfig()`
- **ctor** `getPlugin(identifier)`
- **ctor** `if(identifier != null)`
- **ctor** `join()`
- **method** `public PluginLoadCommand()`
- **ctor** `setBoot(serverConfig, identifier, true)`
- **ctor** `super("load", "server.commands.plugin.load.desc")`
- **ctor** `withFlagArg("boot", "server.commands.plugin.load.boot.desc")`


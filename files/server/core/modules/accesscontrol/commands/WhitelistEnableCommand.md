# server/core/modules/accesscontrol/commands/WhitelistEnableCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/commands/WhitelistEnableCommand.java`

## Types

### class `WhitelistEnableCommand`

```java
public class WhitelistEnableCommand extends CommandBase /* */
```

#### Fields

- `Message MESSAGE_MODULES_WHITELIST_ALREADY_ENABLED`  
  _final_
- `Message MESSAGE_MODULES_WHITELIST_ENABLED`  
  _final_
- `HytaleWhitelistProvider whitelistProvider`  
  _final_

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "on" })`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_MODULES_WHITELIST_ALREADY_ENABLED)`
- **ctor** `sendMessage(MESSAGE_MODULES_WHITELIST_ENABLED)`
- **ctor** `setEnabled(true)`
- **ctor** `setUnavailableInSingleplayer(true)`
- **ctor** `super("enable", "server.commands.whitelist.enable.desc")`
- **ctor** `translation("server.modules.whitelist.alreadyEnabled")`
- **ctor** `translation("server.modules.whitelist.enabled")`
- **method** `public WhitelistEnableCommand(@Nonnull HytaleWhitelistProvider whitelistProvider)`


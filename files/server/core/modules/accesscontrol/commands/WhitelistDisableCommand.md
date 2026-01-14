# server/core/modules/accesscontrol/commands/WhitelistDisableCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/commands/WhitelistDisableCommand.java`

## Types

### class `WhitelistDisableCommand`

```java
public class WhitelistDisableCommand extends CommandBase /* */
```

#### Fields

- `Message MESSAGE_MODULES_WHITELIST_ALREADY_DISABLED`  
  _final_
- `Message MESSAGE_MODULES_WHITELIST_DISABLED`  
  _final_
- `HytaleWhitelistProvider whitelistProvider`  
  _final_

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "off" })`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_MODULES_WHITELIST_DISABLED)`
- **ctor** `sendMessage(MESSAGE_MODULES_WHITELIST_ALREADY_DISABLED)`
- **ctor** `setEnabled(false)`
- **ctor** `setUnavailableInSingleplayer(true)`
- **ctor** `super("disable", "server.commands.whitelist.disable.desc")`
- **ctor** `translation("server.modules.whitelist.disabled")`
- **ctor** `translation("server.modules.whitelist.alreadyDisabled")`
- **method** `public WhitelistDisableCommand(@Nonnull HytaleWhitelistProvider whitelistProvider)`


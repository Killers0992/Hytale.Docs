# server/core/modules/accesscontrol/commands/WhitelistStatusCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/commands/WhitelistStatusCommand.java`

## Types

### class `WhitelistStatusCommand`

```java
public class WhitelistStatusCommand extends CommandBase /* */
```

#### Fields

- `Message MESSAGE_MODULES_WHITELIST_STATUS`  
  _final_
- `HytaleWhitelistProvider whitelistProvider`  
  _final_

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `super("status", "server.commands.whitelist.status.desc")`
- **ctor** `translation("server.modules.whitelist.status")`
- **method** `public WhitelistStatusCommand(@Nonnull HytaleWhitelistProvider whitelistProvider)`


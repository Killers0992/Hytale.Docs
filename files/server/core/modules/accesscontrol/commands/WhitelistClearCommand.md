# server/core/modules/accesscontrol/commands/WhitelistClearCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/commands/WhitelistClearCommand.java`

## Types

### class `WhitelistClearCommand`

```java
public class WhitelistClearCommand extends CommandBase /* */
```

#### Fields

- `Message MESSAGE_MODULES_WHITELIST_CLEARED`  
  _final_
- `HytaleWhitelistProvider whitelistProvider`  
  _final_

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `modify(list -> { /* */ list.clear()`
- **ctor** `sendMessage(MESSAGE_MODULES_WHITELIST_CLEARED)`
- **ctor** `super("clear", "server.commands.whitelist.clear.desc")`
- **ctor** `translation("server.modules.whitelist.cleared")`
- **ctor** `valueOf(true)`
- **method** `public WhitelistClearCommand(@Nonnull HytaleWhitelistProvider whitelistProvider)`


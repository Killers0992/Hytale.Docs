# server/core/modules/accesscontrol/commands/WhitelistListCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/commands/WhitelistListCommand.java`

## Types

### class `WhitelistListCommand`

```java
public class WhitelistListCommand extends CommandBase /* */
```

#### Fields

- `Set<UUID> whitelist`
- `HytaleWhitelistProvider whitelistProvider`  
  _final_

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getList()`
- **ctor** `super("list", "server.commands.whitelist.list.desc")`
- **method** `public WhitelistListCommand(@Nonnull HytaleWhitelistProvider whitelistProvider)`


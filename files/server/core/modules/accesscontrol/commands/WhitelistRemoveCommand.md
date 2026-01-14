# server/core/modules/accesscontrol/commands/WhitelistRemoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/commands/WhitelistRemoveCommand.java`

## Types

### class `WhitelistRemoveCommand`

```java
public class WhitelistRemoveCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `return null`
- `String username`
- `RequiredArg<String> usernameArg`  
  _final_
- `HytaleWhitelistProvider whitelistProvider`  
  _final_

#### Methods / Constructors

- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `printStackTrace()`
- **ctor** `super("remove", "server.commands.whitelist.remove.desc")`
- **method** `public WhitelistRemoveCommand(@Nonnull HytaleWhitelistProvider whitelistProvider)`


# server/core/modules/accesscontrol/commands/WhitelistAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/commands/WhitelistAddCommand.java`

## Types

### class `WhitelistAddCommand`

```java
public class WhitelistAddCommand extends AbstractAsyncCommand /* */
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
- **ctor** `super("add", "server.commands.whitelist.add.desc")`
- **method** `public WhitelistAddCommand(@Nonnull HytaleWhitelistProvider whitelistProvider)`


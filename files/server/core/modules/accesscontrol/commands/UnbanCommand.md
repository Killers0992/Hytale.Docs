# server/core/modules/accesscontrol/commands/UnbanCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/commands/UnbanCommand.java`

## Types

### class `UnbanCommand`

```java
public class UnbanCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `HytaleBanProvider banProvider`  
  _final_
- `return null`
- `String username`
- `RequiredArg<String> usernameArg`  
  _final_

#### Methods / Constructors

- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `printStackTrace()`
- **ctor** `setUnavailableInSingleplayer(true)`
- **ctor** `super("unban", "server.commands.unban.desc")`
- **method** `public UnbanCommand(@Nonnull HytaleBanProvider banProvider)`


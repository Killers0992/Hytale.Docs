# server/core/modules/accesscontrol/commands/BanCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/commands/BanCommand.java`

## Types

### class `BanCommand`

```java
public class BanCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `String afterUsername`
- `InfiniteBan ban`
- `HytaleBanProvider banProvider`  
  _final_
- `CompletableFuture<Optional<String>> disconnectReason`
- `PlayerRef player`
- `String rawInput`
- `OptionalArg<String> reasonArg`  
  _final_
- `RequiredArg<String> usernameArg`  
  _final_
- `int usernameIndex`

#### Methods / Constructors

- **method** `public BanCommand(@Nonnull HytaleBanProvider banProvider)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getDisconnectReason(uuid)`
- **ctor** `getInputString()`
- **ctor** `getPlayer(uuid)`
- **ctor** `if(player != null)`
- **ctor** `indexOf(username)`
- **ctor** `setUnavailableInSingleplayer(true)`
- **ctor** `super("ban", "server.commands.ban.desc")`
- **ctor** `trim()`


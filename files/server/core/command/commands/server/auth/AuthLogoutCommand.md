# server/core/command/commands/server/auth/AuthLogoutCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/auth/AuthLogoutCommand.java`

## Types

### class `AuthLogoutCommand`

```java
public class AuthLogoutCommand extends CommandBase /* */
```

#### Fields

- `ServerAuthManager authManager`
- `Message MESSAGE_NOT_AUTHENTICATED`  
  _final_
- `Message MESSAGE_SINGLEPLAYER`  
  _final_
- `Message MESSAGE_SUCCESS`  
  _final_
- `ServerAuthManager.AuthMode previousMode`

#### Methods / Constructors

- **method** `public AuthLogoutCommand()`
- **ctor** `color(Color.RED)`
- **ctor** `color(Color.YELLOW)`
- **ctor** `color(Color.GREEN)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getAuthMode()`
- **ctor** `getInstance()`
- **ctor** `logout()`
- **ctor** `sendMessage(MESSAGE_SINGLEPLAYER)`
- **ctor** `sendMessage(MESSAGE_NOT_AUTHENTICATED)`
- **ctor** `super("logout", "server.commands.auth.logout.desc")`


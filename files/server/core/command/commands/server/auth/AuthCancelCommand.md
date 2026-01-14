# server/core/command/commands/server/auth/AuthCancelCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/auth/AuthCancelCommand.java`

## Types

### class `AuthCancelCommand`

```java
public class AuthCancelCommand extends CommandBase /* */
```

#### Fields

- `ServerAuthManager authManager`
- `Message MESSAGE_NOTHING`  
  _final_
- `Message MESSAGE_SINGLEPLAYER`  
  _final_
- `Message MESSAGE_SUCCESS`  
  _final_

#### Methods / Constructors

- **method** `public AuthCancelCommand()`
- **ctor** `color(Color.RED)`
- **ctor** `color(Color.YELLOW)`
- **ctor** `color(Color.YELLOW)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getInstance()`
- **ctor** `sendMessage(MESSAGE_SINGLEPLAYER)`
- **ctor** `sendMessage(MESSAGE_SUCCESS)`
- **ctor** `sendMessage(MESSAGE_NOTHING)`
- **ctor** `super("cancel", "server.commands.auth.cancel.desc")`


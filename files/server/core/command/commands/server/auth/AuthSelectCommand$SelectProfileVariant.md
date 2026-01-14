# server/core/command/commands/server/auth/AuthSelectCommand$SelectProfileVariant.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/auth/AuthSelectCommand$SelectProfileVariant.java`

## Types

### class `SelectProfileVariant`

```java
class SelectProfileVariant extends CommandBase /* */
```

#### Fields

- `ServerAuthManager authManager`
- `int index`
- `RequiredArg<String> profileArg`  
  _final_
- `String selection`
- `boolean success`

#### Methods / Constructors

- **ctor** `catch(NumberFormatException e)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getInstance()`
- **ctor** `if(success)`
- **ctor** `parseInt(selection)`
- **ctor** `selectPendingProfile(index)`
- **ctor** `selectPendingProfileByUsername(selection)`
- **ctor** `SelectProfileVariant()`
- **ctor** `sendMessage(AuthSelectCommand.MESSAGE_NO_PENDING)`
- **ctor** `sendMessage(AuthSelectCommand.MESSAGE_SUCCESS)`
- **ctor** `sendMessage(AuthSelectCommand.MESSAGE_FAILED)`
- **ctor** `super("server.commands.auth.select.variant.desc")`


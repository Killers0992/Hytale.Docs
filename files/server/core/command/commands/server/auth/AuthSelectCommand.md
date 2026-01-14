# server/core/command/commands/server/auth/AuthSelectCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/auth/AuthSelectCommand.java`

## Types

### class `AuthSelectCommand`

```java
public class AuthSelectCommand extends CommandBase /* */
```

#### Fields

- `ServerAuthManager authManager`
- `ServerAuthManager authManager`
- `int i`
- `int index`
- `Message MESSAGE_AVAILABLE_PROFILES`  
  _final_
- `Message MESSAGE_FAILED`  
  _final_
- `Message MESSAGE_NO_PENDING`  
  _final_
- `Message MESSAGE_SUCCESS`  
  _final_
- `Message MESSAGE_USAGE`  
  _final_
- `RequiredArg<String> profileArg`  
  _final_
- `SessionServiceClient.GameProfile[] profiles`
- `String selection`
- `boolean success`

#### Methods / Constructors

- **method** `public AuthSelectCommand()`
- **ctor** `catch(NumberFormatException e)`
- **ctor** `color(Color.YELLOW)`
- **ctor** `color(Color.GREEN)`
- **ctor** `color(Color.RED)`
- **ctor** `color(Color.YELLOW)`
- **ctor** `color(Color.GRAY)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(int i = 0; i < profiles.length; i++)`
- **ctor** `get(context)`
- **ctor** `getInstance()`
- **ctor** `getInstance()`
- **ctor** `getPendingProfiles()`
- **ctor** `if(profiles != null)`
- **ctor** `if(success)`
- **ctor** `parseInt(selection)`
- **ctor** `selectPendingProfile(index)`
- **ctor** `selectPendingProfileByUsername(selection)`
- **ctor** `SelectProfileVariant()`
- **ctor** `sendMessage(MESSAGE_NO_PENDING)`
- **ctor** `sendMessage(MESSAGE_AVAILABLE_PROFILES)`
- **ctor** `sendMessage(MESSAGE_USAGE)`
- **ctor** `sendMessage(AuthSelectCommand.MESSAGE_NO_PENDING)`
- **ctor** `sendMessage(AuthSelectCommand.MESSAGE_SUCCESS)`
- **ctor** `sendMessage(AuthSelectCommand.MESSAGE_FAILED)`
- **ctor** `sendProfileList(context, profiles)`
- **method** `void sendProfileList(@Nonnull CommandContext context, @Nonnull SessionServiceClient.GameProfile[] profiles)`  
  _static_
- **ctor** `super("select", "server.commands.auth.select.desc")`
- **ctor** `super("server.commands.auth.select.variant.desc")`

### class `SelectProfileVariant`

```java
static class SelectProfileVariant extends CommandBase /* */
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


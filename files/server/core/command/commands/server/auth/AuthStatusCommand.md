# server/core/command/commands/server/auth/AuthStatusCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/auth/AuthStatusCommand.java`

## Types

### class `AuthStatusCommand`

```java
public class AuthStatusCommand extends CommandBase /* */
```

#### Fields

- `ServerAuthManager authManager`
- `String certificateStatus`
- `Message connectionModeMessage`
- `Instant expiry`
- `String expiryStatus`
- `String fingerprint`
- `long hours`
- `Message identityTokenStatus`
- `Message MESSAGE_STATUS_CONNECTION_MODE_AUTHENTICATED`  
  _final_
- `Message MESSAGE_STATUS_CONNECTION_MODE_INSECURE`  
  _final_
- `Message MESSAGE_STATUS_CONNECTION_MODE_OFFLINE`  
  _final_
- `Message MESSAGE_STATUS_HEADER`  
  _final_
- `Message MESSAGE_STATUS_HELP`  
  _final_
- `Message MESSAGE_STATUS_MODE_EXTERNAL`  
  _final_
- `Message MESSAGE_STATUS_MODE_NONE`  
  _final_
- `Message MESSAGE_STATUS_MODE_OAUTH_BROWSER`  
  _final_
- `Message MESSAGE_STATUS_MODE_OAUTH_DEVICE`  
  _final_
- `Message MESSAGE_STATUS_MODE_OAUTH_STORE`  
  _final_
- `Message MESSAGE_STATUS_MODE_SINGLEPLAYER`  
  _final_
- `Message MESSAGE_STATUS_PENDING`  
  _final_
- `Message MESSAGE_STATUS_TOKEN_MISSING`  
  _final_
- `Message MESSAGE_STATUS_TOKEN_PRESENT`  
  _final_
- `long minutes`
- `ServerAuthManager.AuthMode mode`
- `Message modeMessage`
- `String name`
- `SessionServiceClient.GameProfile profile`
- `String profileInfo`
- `SessionServiceClient.GameProfile[] profiles`
- `long seconds`
- `long secondsRemaining`
- `Message sessionTokenStatus`

#### Methods / Constructors

- **method** `public AuthStatusCommand()`
- **ctor** `color(Color.GREEN)`
- **ctor** `color(Color.YELLOW)`
- **ctor** `color(Color.ORANGE)`
- **ctor** `color(Color.RED)`
- **ctor** `color(Color.GREEN)`
- **ctor** `color(Color.GREEN)`
- **ctor** `color(Color.GREEN)`
- **ctor** `color(Color.GREEN)`
- **ctor** `color(Color.GREEN)`
- **ctor** `color(Color.GREEN)`
- **ctor** `color(Color.RED)`
- **ctor** `color(Color.YELLOW)`
- **ctor** `color(Color.YELLOW)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getAuthMode()`
- **ctor** `getEpochSecond()`
- **ctor** `getInstance()`
- **ctor** `getPendingProfiles()`
- **ctor** `getSelectedProfile()`
- **ctor** `getServerCertificateFingerprint()`
- **ctor** `getTokenExpiry()`
- **ctor** `if(profile != null)`
- **ctor** `if(expiry != null)`
- **ctor** `if(secondsRemaining > 0L)`
- **ctor** `if(profiles != null)`
- **method** `new MatchException(null, null)`
- **method** `new MatchException(null, null)`
- **ctor** `sendMessage(MESSAGE_STATUS_PENDING)`
- **ctor** `sendMessage(MESSAGE_STATUS_HELP)`
- **ctor** `sendProfileList(context, profiles)`
- **ctor** `super("status", "server.commands.auth.status.desc")`
- **ctor** `switch(mode)`
- **ctor** `translation("server.commands.auth.status.format")`


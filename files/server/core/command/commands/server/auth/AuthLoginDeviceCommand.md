# server/core/command/commands/server/auth/AuthLoginDeviceCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/auth/AuthLoginDeviceCommand.java`

## Types

### class `AuthLoginDeviceCommand`

```java
public class AuthLoginDeviceCommand extends CommandBase /* */
```

#### Fields

- `ServerAuthManager authManager`
- `Message MESSAGE_ALREADY_AUTHENTICATED`  
  _final_
- `Message MESSAGE_FAILED`  
  _final_
- `Message MESSAGE_PENDING`  
  _final_
- `Message MESSAGE_SINGLEPLAYER`  
  _final_
- `Message MESSAGE_STARTING`  
  _final_
- `Message MESSAGE_SUCCESS`  
  _final_
- `SessionServiceClient.GameProfile[] profiles`

#### Methods / Constructors

- **method** `public AuthLoginDeviceCommand()`
- **ctor** `color(Color.RED)`
- **ctor** `color(Color.YELLOW)`
- **ctor** `color(Color.YELLOW)`
- **ctor** `color(Color.GREEN)`
- **ctor** `color(Color.RED)`
- **ctor** `color(Color.YELLOW)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getInstance()`
- **ctor** `getPendingProfiles()`
- **ctor** `if(verificationUriComplete != null)`
- **ctor** `log("===================================================================")`
- **ctor** `log("DEVICE AUTHORIZATION")`
- **ctor** `log("===================================================================")`
- **ctor** `log("Visit: %s", verificationUri)`
- **ctor** `log("Enter code: %s", userCode)`
- **ctor** `log("Or visit: %s", verificationUriComplete)`
- **ctor** `log("===================================================================")`
- **method** `void onFlowInfo(String userCode, String verificationUri, String verificationUriComplete, int expiresIn)`  
  _public_
- **ctor** `sendMessage(MESSAGE_SINGLEPLAYER)`
- **ctor** `sendMessage(MESSAGE_ALREADY_AUTHENTICATED)`
- **ctor** `sendMessage(MESSAGE_STARTING)`
- **ctor** `sendMessage(MESSAGE_SUCCESS)`
- **ctor** `sendMessage(MESSAGE_PENDING)`
- **ctor** `sendMessage(MESSAGE_FAILED)`
- **ctor** `sendPersistenceFeedback(context)`
- **ctor** `sendProfileList(context, profiles)`
- **ctor** `super("device", "server.commands.auth.login.device.desc")`
- **ctor** `thenAccept(result -> { /* */ SessionServiceClient.GameProfile[] profiles; /* */ switch (result)`

### class `AuthFlow`

```java
static class AuthFlow extends OAuthDeviceFlow
```

#### Methods / Constructors

- **ctor** `if(verificationUriComplete != null)`
- **ctor** `log("===================================================================")`
- **ctor** `log("DEVICE AUTHORIZATION")`
- **ctor** `log("===================================================================")`
- **ctor** `log("Visit: %s", verificationUri)`
- **ctor** `log("Enter code: %s", userCode)`
- **ctor** `log("Or visit: %s", verificationUriComplete)`
- **ctor** `log("===================================================================")`
- **method** `void onFlowInfo(String userCode, String verificationUri, String verificationUriComplete, int expiresIn)`  
  _public_


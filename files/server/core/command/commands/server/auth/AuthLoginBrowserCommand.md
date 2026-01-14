# server/core/command/commands/server/auth/AuthLoginBrowserCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/auth/AuthLoginBrowserCommand.java`

## Types

### class `AuthLoginBrowserCommand`

```java
public class AuthLoginBrowserCommand extends CommandBase /* */
```

#### Fields

- `ServerAuthManager authManager`
- `String availableTypes`
- `Message MESSAGE_ALREADY_AUTHENTICATED`  
  _final_
- `Message MESSAGE_FAILED`  
  _final_
- `Message MESSAGE_PENDING`  
  _final_
- `Message MESSAGE_PERSISTENCE_MEMORY`  
  _final_
- `Message MESSAGE_PERSISTENCE_SAVED`  
  _final_
- `Message MESSAGE_SINGLEPLAYER`  
  _final_
- `Message MESSAGE_STARTING`  
  _final_
- `Message MESSAGE_SUCCESS`  
  _final_
- `SessionServiceClient.GameProfile[] profiles`
- `AuthCredentialStoreProvider provider`
- `String typeName`

#### Methods / Constructors

- **method** `public AuthLoginBrowserCommand()`
- **ctor** `catch(Exception e)`
- **ctor** `color(Color.RED)`
- **ctor** `color(Color.YELLOW)`
- **ctor** `color(Color.YELLOW)`
- **ctor** `color(Color.GREEN)`
- **ctor** `color(Color.RED)`
- **ctor** `color(Color.YELLOW)`
- **ctor** `color(Color.ORANGE)`
- **ctor** `color(Color.GREEN)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getAuthCredentialStoreProvider()`
- **ctor** `getInstance()`
- **ctor** `getPendingProfiles()`
- **ctor** `if(provider instanceof com.hypixel.hytale.server.core.auth.MemoryAuthCredentialStoreProvider)`
- **ctor** `log("Starting OAuth browser flow...")`
- **ctor** `log("===================================================================")`
- **ctor** `log("Please open this URL in your browser to authenticate:")`
- **ctor** `log("%s", authUrl)`
- **ctor** `log("===================================================================")`
- **ctor** `log("Browser opened automatically.")`
- **ctor** `log("Could not open browser automatically. Please open the URL manually.")`
- **method** `void onFlowInfo(String authUrl)`  
  _public_
- **ctor** `sendMessage(MESSAGE_SINGLEPLAYER)`
- **ctor** `sendMessage(MESSAGE_ALREADY_AUTHENTICATED)`
- **ctor** `sendMessage(MESSAGE_STARTING)`
- **ctor** `sendMessage(MESSAGE_SUCCESS)`
- **ctor** `sendMessage(MESSAGE_PENDING)`
- **ctor** `sendMessage(MESSAGE_FAILED)`
- **ctor** `sendPersistenceFeedback(context)`
- **method** `void sendPersistenceFeedback(@Nonnull CommandContext context)`  
  _static_
- **ctor** `sendProfileList(context, profiles)`
- **ctor** `super("browser", "server.commands.auth.login.browser.desc")`
- **ctor** `thenAccept(result -> { /* */ SessionServiceClient.GameProfile[] profiles; /* */ switch (result)`

### class `AuthFlow`

```java
static class AuthFlow extends OAuthBrowserFlow
```

#### Methods / Constructors

- **ctor** `catch(Exception e)`
- **ctor** `log("Starting OAuth browser flow...")`
- **ctor** `log("===================================================================")`
- **ctor** `log("Please open this URL in your browser to authenticate:")`
- **ctor** `log("%s", authUrl)`
- **ctor** `log("===================================================================")`
- **ctor** `log("Browser opened automatically.")`
- **ctor** `log("Could not open browser automatically. Please open the URL manually.")`
- **method** `void onFlowInfo(String authUrl)`  
  _public_


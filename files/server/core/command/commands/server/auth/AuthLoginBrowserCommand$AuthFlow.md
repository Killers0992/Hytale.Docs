# server/core/command/commands/server/auth/AuthLoginBrowserCommand$AuthFlow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/auth/AuthLoginBrowserCommand$AuthFlow.java`

## Types

### class `AuthFlow`

```java
class AuthFlow extends OAuthBrowserFlow /* */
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


# server/core/command/commands/server/auth/AuthLoginDeviceCommand$AuthFlow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/auth/AuthLoginDeviceCommand$AuthFlow.java`

## Types

### class `AuthFlow`

```java
class AuthFlow extends OAuthDeviceFlow /* */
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


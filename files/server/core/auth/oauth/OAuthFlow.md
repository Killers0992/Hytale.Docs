# server/core/auth/oauth/OAuthFlow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/auth/oauth/OAuthFlow.java`

## Types

### class `OAuthFlow`

```java
abstract class OAuthFlow
```

#### Fields

- `String errorMessage`  
  _private_
- `CompletableFuture<OAuthResult> future`  
  _final_
- `OAuthResult result`  
  _private_
- `OAuthClient.TokenResponse tokenResponse`  
  _private_

#### Methods / Constructors

- **ctor** `complete(this.result)`
- **method** `String getErrorMessage()`  
  _public_
- **method** `CompletableFuture<OAuthResult> getFuture()`  
  _public_
- **method** `OAuthResult getResult()`  
  _public_
- **method** `OAuthClient.TokenResponse getTokenResponse()`  
  _public_
- **method** `void onFailure(String errorMessage)`  
  _final_
- **method** `void onSuccess(OAuthClient.TokenResponse tokenResponse)`  
  _final_


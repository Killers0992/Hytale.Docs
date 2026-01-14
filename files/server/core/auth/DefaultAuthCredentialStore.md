# server/core/auth/DefaultAuthCredentialStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/auth/DefaultAuthCredentialStore.java`

## Types

### class `DefaultAuthCredentialStore`

```java
public class DefaultAuthCredentialStore implements IAuthCredentialStore
```

#### Fields

- `UUID profile`  
  _private_
- `IAuthCredentialStore.OAuthTokens tokens`  
  _private_

#### Methods / Constructors

- **method** `void clear()`  
  _public_
- **method** `UUID getProfile()`  
  _public_
- **method** `IAuthCredentialStore.OAuthTokens getTokens()`  
  _public_
- **ctor** `OAuthTokens(null, null, null)`
- **ctor** `OAuthTokens(null, null, null)`
- **method** `void setProfile(@Nullable UUID uuid)`  
  _public_
- **method** `void setTokens(@Nonnull IAuthCredentialStore.OAuthTokens tokens)`  
  _public_


# server/core/auth/IAuthCredentialStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/auth/IAuthCredentialStore.java`

## Types

### interface `IAuthCredentialStore`

```java
public interface IAuthCredentialStore
```

### class `OAuthTokens`

```java
final class OAuthTokens extends Record
```

#### Fields

- `String accessToken`  
  _final_
- `Instant accessTokenExpiresAt`  
  _final_
- `String refreshToken`  
  _final_

#### Methods / Constructors

- **method** `String accessToken()`  
  _public_
- **method** `Instant accessTokenExpiresAt()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `boolean isValid()`  
  _public_
- **method** `public OAuthTokens(@Nullable String accessToken, @Nullable String refreshToken, @Nullable Instant accessTokenExpiresAt)`
- **method** `String refreshToken()`  
  _public_
- **ctor** `return(this.refreshToken != null)`
- **method** `String toString()`  
  _final_


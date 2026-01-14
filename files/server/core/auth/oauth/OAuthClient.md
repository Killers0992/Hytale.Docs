# server/core/auth/oauth/OAuthClient.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/auth/oauth/OAuthClient.java`

## Types

### class `OAuthClient`

```java
public class OAuthClient
```

### class `DeviceAuthResponse`

```java
final class DeviceAuthResponse extends Record
```

### class `TokenResponse`

```java
final class TokenResponse extends Record
```

#### Fields

- `String accessToken`  
  _final_
- `String error`  
  _final_
- `int expiresIn`  
  _final_
- `String idToken`  
  _final_
- `String refreshToken`  
  _final_

#### Methods / Constructors

- **method** `String accessToken()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `String error()`  
  _public_
- **method** `int expiresIn()`  
  _public_
- **method** `int hashCode()`  
  _final_
- **method** `String idToken()`  
  _public_
- **method** `boolean isSuccess()`  
  _public_
- **method** `String refreshToken()`  
  _public_
- **ctor** `return(this.error == null && this.accessToken != null)`
- **method** `public TokenResponse(@Nullable String accessToken, @Nullable String refreshToken, @Nullable String idToken, @Nullable String error, int expiresIn)`
- **method** `String toString()`  
  _final_


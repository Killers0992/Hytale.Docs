# server/core/auth/SessionServiceClient.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/auth/SessionServiceClient.java`

## Types

### class `SessionServiceClient`

```java
public class SessionServiceClient
```

#### Fields

- `String accessToken`  
  _public_
- `String alg`  
  _public_
- `AuthGrantResponse authGrantResponse`
- `String authorizationGrant`  
  _public_
- `String body`
- `BuilderCodec<AuthGrantResponse> CODEC`  
  _final_
- `BuilderCodec<AccessTokenResponse> CODEC`  
  _final_
- `BuilderCodec<GameSessionResponse> CODEC`  
  _final_
- `BuilderCodec<JwksResponse> CODEC`  
  _final_
- `BuilderCodec<JwkKey> CODEC`  
  _final_
- `BuilderCodec<LauncherDataResponse> CODEC`  
  _final_
- `BuilderCodec<GameProfile> CODEC`  
  _final_
- `String crv`  
  _public_
- `LauncherDataResponse data`
- `String e`  
  _public_
- `String expiresAt`  
  _public_
- `HttpClient httpClient`  
  _final_
- `String identityToken`  
  _public_
- `String jsonBody`
- `String jsonBody`
- `JwksResponse jwks`
- `return jwks`
- `SessionServiceClient.JwkKey[] keys`  
  _public_
- `String kid`  
  _public_
- `String kty`  
  _public_
- `HytaleLogger LOGGER`  
  _final_
- `String n`  
  _public_
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `UUID owner`  
  _public_
- `SessionServiceClient.GameProfile[] profiles`  
  _public_
- `HttpRequest request`
- `HttpRequest request`
- `HttpRequest request`
- `HttpRequest request`
- `HttpRequest request`
- `HttpRequest request`
- `HttpRequest request`
- `Duration REQUEST_TIMEOUT`  
  _final_
- `HttpResponse<String> response`
- `HttpResponse<String> response`
- `HttpResponse<String> response`
- `HttpResponse<String> response`
- `HttpResponse<String> response`
- `HttpResponse<String> response`
- `HttpResponse<String> response`
- `GameSessionResponse sessionResponse`
- `return sessionResponse`
- `GameSessionResponse sessionResponse`
- `return sessionResponse`
- `String sessionServiceUrl`  
  _final_
- `String sessionToken`  
  _public_
- `AccessTokenResponse tokenResponse`
- `String use`  
  _public_
- `String username`  
  _public_
- `UUID uuid`  
  _public_
- `String x`  
  _public_
- `String y`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `catch(IOException e)`
- **ctor** `catch(InterruptedException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(InterruptedException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(InterruptedException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(InterruptedException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(InterruptedException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(InterruptedException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(InterruptedException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **method** `GameSessionResponse createGameSession(@Nonnull String oauthAccessToken, @Nonnull UUID profileUuid)`  
  _public_
- **method** `String escapeJsonString(String value)`  
  _static_
- **method** `CompletableFuture<String> exchangeAuthGrantForTokenAsync(@Nonnull String authorizationGrant, @Nonnull String x509Fingerprint, @Nonnull String bearerToken)`  
  _public_
- **method** `KeyedCodec<T> externalKey(String key, Codec<T> codec)`
- **ctor** `forEnclosingClass()`
- **method** `Instant getExpiresAtInstant()`  
  _public_
- **method** `GameProfile[] getGameProfiles(@Nonnull String oauthAccessToken)`  
  _public_
- **method** `JwksResponse getJwks()`  
  _public_
- **ctor** `if(authGrantResponse == null || authGrantResponse.authorizationGrant == null)`
- **ctor** `if(tokenResponse == null || tokenResponse.accessToken == null)`
- **ctor** `if(jwks == null || jwks.keys == null || jwks.keys.length == 0)`
- **ctor** `if(data == null || data.profiles == null)`
- **ctor** `if(sessionResponse == null || sessionResponse.identityToken == null)`
- **ctor** `if(sessionResponse == null || sessionResponse.identityToken == null)`
- **method** `new IllegalArgumentException("Session Service URL cannot be null or empty")`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **method** `new KeyedCodec(key, codec, false, true)`
- **ctor** `log("Session Service client initialized for: %s", this.sessionServiceUrl)`
- **ctor** `log("Requesting authorization grant with identity token, aud='%s'", serverAudience)`
- **ctor** `log("Session Service response missing authorizationGrant field")`
- **ctor** `log("Successfully obtained authorization grant")`
- **ctor** `log("Request interrupted while obtaining authorization grant")`
- **ctor** `log("Exchanging authorization grant for access token")`
- **ctor** `log("Request body: %s", jsonBody)`
- **ctor** `log("Session Service response missing accessToken field")`
- **ctor** `log("Successfully obtained access token")`
- **ctor** `log("Request interrupted while exchanging auth grant")`
- **ctor** `log("Fetching JWKS from Session Service")`
- **ctor** `log("Successfully fetched JWKS with %d keys", jwks.keys.length)`
- **ctor** `log("Request interrupted while fetching JWKS")`
- **ctor** `log("Fetching game profiles...")`
- **ctor** `log("Account Data returned invalid response")`
- **ctor** `log("Request interrupted while fetching profiles")`
- **ctor** `log("Creating game session...")`
- **ctor** `log("Session Service returned invalid response")`
- **ctor** `log("Successfully created game session")`
- **ctor** `log("Request interrupted while creating session")`
- **ctor** `log("Refreshing game session...")`
- **ctor** `log("Successfully refreshed game session")`
- **ctor** `log("Request interrupted while refreshing session")`
- **ctor** `log("Terminating game session...")`
- **ctor** `log("Game session terminated")`
- **ctor** `log("Request interrupted while terminating session")`
- **ctor** `ofSeconds(5L)`
- **ctor** `parse(this.expiresAt)`
- **method** `CompletableFuture<GameSessionResponse> refreshSessionAsync(@Nonnull String sessionToken)`  
  _public_
- **ctor** `replace("\t", "\\t")`
- **method** `CompletableFuture<String> requestAuthorizationGrantAsync(@Nonnull String identityToken, @Nonnull String serverAudience, @Nonnull String bearerToken)`  
  _public_
- **method** `public SessionServiceClient(@Nonnull String sessionServiceUrl)`
- **method** `void terminateSession(@Nonnull String sessionToken)`  
  _public_

### class `AuthGrantResponse`

```java
static class AuthGrantResponse
```

#### Fields

- `String authorizationGrant`  
  _public_
- `BuilderCodec<AuthGrantResponse> CODEC`  
  _final_

#### Methods / Constructors

- **ctor** `build()`

### class `AccessTokenResponse`

```java
static class AccessTokenResponse
```

#### Fields

- `String accessToken`  
  _public_
- `BuilderCodec<AccessTokenResponse> CODEC`  
  _final_

#### Methods / Constructors

- **ctor** `build()`

### class `GameSessionResponse`

```java
static class GameSessionResponse
```

#### Fields

- `BuilderCodec<GameSessionResponse> CODEC`  
  _final_
- `String expiresAt`  
  _public_
- `String identityToken`  
  _public_
- `return null`
- `return null`
- `String sessionToken`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `catch(Exception e)`
- **method** `Instant getExpiresAtInstant()`  
  _public_
- **ctor** `parse(this.expiresAt)`

### class `JwksResponse`

```java
static class JwksResponse
```

#### Fields

- `BuilderCodec<JwksResponse> CODEC`  
  _final_
- `SessionServiceClient.JwkKey[] keys`  
  _public_

#### Methods / Constructors

- **ctor** `build()`

### class `JwkKey`

```java
static class JwkKey
```

#### Fields

- `String alg`  
  _public_
- `BuilderCodec<JwkKey> CODEC`  
  _final_
- `String crv`  
  _public_
- `String e`  
  _public_
- `String kid`  
  _public_
- `String kty`  
  _public_
- `String n`  
  _public_
- `String use`  
  _public_
- `String x`  
  _public_
- `String y`  
  _public_

#### Methods / Constructors

- **ctor** `build()`

### class `LauncherDataResponse`

```java
static class LauncherDataResponse
```

#### Fields

- `BuilderCodec<LauncherDataResponse> CODEC`  
  _final_
- `UUID owner`  
  _public_
- `SessionServiceClient.GameProfile[] profiles`  
  _public_

#### Methods / Constructors

- **ctor** `build()`

### class `GameProfile`

```java
static class GameProfile
```

#### Fields

- `BuilderCodec<GameProfile> CODEC`  
  _final_
- `String username`  
  _public_
- `UUID uuid`  
  _public_

#### Methods / Constructors

- **ctor** `build()`


# server/core/auth/JWTValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/auth/JWTValidator.java`

## Types

### class `JWTValidator`

```java
public class JWTValidator
```

#### Fields

- `JWSAlgorithm algorithm`
- `JWSAlgorithm algorithm`
- `JWSAlgorithm algorithm`
- `String audience`  
  _public_
- `JWKSet cachedJwkSet`  
  _volatile_
- `String certificateFingerprint`  
  _public_
- `JWTClaims claims`
- `return claims`
- `IdentityTokenClaims claims`
- `return claims`
- `SessionTokenClaims claims`
- `return claims`
- `JWTClaimsSet claimsSet`
- `JWTClaimsSet claimsSet`
- `JWTClaimsSet claimsSet`
- `long clockSkewSeconds`
- `long clockSkewSeconds`
- `long clockSkewSeconds`
- `Object> cnfClaim`
- `OctetKeyPair ed25519Key`
- `CompletableFuture<JWKSet> existing`
- `String expectedAudience`  
  _final_
- `String expectedIssuer`  
  _final_
- `Long expiresAt`  
  _public_
- `Long expiresAt`  
  _public_
- `Long expiresAt`  
  _public_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `JWKSet freshJwkSet`
- `String ipAddress`  
  _public_
- `Long issuedAt`  
  _public_
- `Long issuedAt`  
  _public_
- `Long issuedAt`  
  _public_
- `String issuer`  
  _public_
- `String issuer`  
  _public_
- `String issuer`  
  _public_
- `String json`
- `JWK jwk`
- `ArrayList<JWK> jwkList`
- `long jwksCacheDurationMs`  
  _final_
- `long jwksCacheExpiry`  
  _volatile_
- `JWKSet jwkSet`
- `ReentrantLock jwksFetchLock`  
  _final_
- `SessionServiceClient.JwksResponse jwksResponse`
- `String keyId`
- `for kid`
- `key kid`
- `HytaleLogger LOGGER`  
  _final_
- `JWKSet newSet`
- `return newSet`
- `Long notBefore`  
  _public_
- `Long notBefore`  
  _public_
- `Long notBefore`  
  _public_
- `long now`
- `long nowSeconds`
- `long nowSeconds`
- `long nowSeconds`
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
- `return null`
- `return null`
- `return null`
- `return null`
- `OctetKeyPair okp`
- `CompletableFuture<JWKSet> pendingFetch`  
  _volatile_
- `String scope`  
  _public_
- `SessionServiceClient sessionServiceClient`  
  _final_
- `SignedJWT signedJWT`
- `SignedJWT signedJWT`
- `SignedJWT signedJWT`
- `String subject`  
  _public_
- `String subject`  
  _public_
- `String subject`  
  _public_
- `JWSAlgorithm SUPPORTED_ALGORITHM`  
  _final_
- `return true`
- `return true`
- `String username`  
  _public_
- `String username`  
  _public_
- `boolean valid`
- `return valid`
- `Ed25519Verifier verifier`

#### Methods / Constructors

- **ctor** `add(jwk)`
- **ctor** `catch(ParseException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(ParseException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(ParseException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `convertToJWK(key)`
- **method** `JWK convertToJWK(SessionServiceClient.JwkKey key)`  
  _private_
- **ctor** `currentTimeMillis()`
- **method** `new Ed25519Verifier(ed25519Key)`
- **method** `JWKSet fetchJwksFromService()`  
  _private_
- **ctor** `for(SessionServiceClient.JwkKey key : jwksResponse.keys)`
- **ctor** `forEnclosingClass()`
- **ctor** `format("{\"kty\":\"OKP\",\"crv\":\"%s\",\"x\":\"%s\",\"kid\":\"%s\",\"alg\":\"EdDSA\"}", new Object[] { key.crv, key.x, key.kid })`
- **ctor** `fromString(this.subject)`
- **ctor** `fromString(this.subject)`
- **ctor** `get("x5t#S256")`
- **ctor** `getAlgorithm()`
- **ctor** `getAlgorithm()`
- **ctor** `getAlgorithm()`
- **ctor** `getEpochSecond()`
- **ctor** `getEpochSecond()`
- **ctor** `getEpochSecond()`
- **ctor** `getIssuer()`
- **ctor** `getIssuer()`
- **ctor** `getIssuer()`
- **ctor** `getJSONObjectClaim("cnf")`
- **ctor** `getJwks()`
- **method** `JWKSet getJwkSet()`  
  _private_
- **method** `return getJwkSet(false)`
- **method** `JWKSet getJwkSet(boolean forceRefresh)`  
  _private_
- **ctor** `getJwkSet()`
- **ctor** `getJwkSet(true)`
- **ctor** `getJWTClaimsSet()`
- **ctor** `getJWTClaimsSet()`
- **ctor** `getJWTClaimsSet()`
- **ctor** `getKeyID()`
- **method** `String[] getScopes()`  
  _public_
- **ctor** `getStringClaim("username")`
- **ctor** `getStringClaim("ip")`
- **ctor** `getStringClaim("username")`
- **ctor** `getStringClaim("scope")`
- **ctor** `getSubject()`
- **ctor** `getSubject()`
- **ctor** `getSubject()`
- **method** `UUID getSubjectAsUUID()`  
  _public_
- **method** `UUID getSubjectAsUUID()`  
  _public_
- **method** `boolean hasScope(@Nonnull String targetScope)`  
  _public_
- **method** `new IdentityTokenClaims()`
- **ctor** `if(cnfClaim != null)`
- **ctor** `if(jwk instanceof OctetKeyPair)`
- **ctor** `if(ed25519Key == null)`
- **ctor** `if(valid)`
- **ctor** `if(!forceRefresh && this.cachedJwkSet != null && now < this.jwksCacheExpiry)`
- **ctor** `if(!forceRefresh && this.cachedJwkSet != null && now < this.jwksCacheExpiry)`
- **ctor** `if(forceRefresh)`
- **ctor** `if(jwksResponse == null || jwksResponse.keys == null || jwksResponse.keys.length == 0)`
- **ctor** `if(jwk != null)`
- **ctor** `if(jwkSet == null)`
- **ctor** `if(claims.expiresAt == null)`
- **ctor** `if(claims.expiresAt == null)`
- **method** `void invalidateJwksCache()`  
  _public_
- **ctor** `join()`
- **ctor** `join()`
- **method** `new JWKSet(jwkList)`
- **method** `new JWTClaims()`
- **method** `public JWTValidator(@Nonnull SessionServiceClient sessionServiceClient, @Nonnull String expectedIssuer, @Nonnull String expectedAudience)`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `log("Access token is empty")`
- **ctor** `log("JWT signature verification failed")`
- **ctor** `log("Invalid issuer: expected %s, got %s", this.expectedIssuer, claims.issuer)`
- **ctor** `log("Invalid audience: expected %s, got %s", this.expectedAudience, claims.audience)`
- **ctor** `log("Certificate binding validation failed")`
- **ctor** `log("Failed to parse JWT")`
- **ctor** `log("JWT validation error")`
- **ctor** `log("No Ed25519 key found for kid=%s", keyId)`
- **ctor** `log("JWT signature verified with key kid=%s", keyId)`
- **ctor** `log("JWT signature verification failed")`
- **ctor** `log("Failed to fetch JWKS or no keys available")`
- **ctor** `log("No valid JWKs found in JWKS response")`
- **ctor** `log("Failed to parse JWKS")`
- **ctor** `log("Signature verification failed with cached JWKS, retrying with fresh keys")`
- **ctor** `log("Failed to parse Ed25519 key")`
- **ctor** `log("Identity token is empty")`
- **ctor** `log("Identity token signature verification failed")`
- **ctor** `log("Invalid identity token issuer: expected %s, got %s", this.expectedIssuer, claims.issuer)`
- **ctor** `log("Identity token missing expiration claim")`
- **ctor** `log("Identity token has invalid or missing subject UUID")`
- **ctor** `log("Failed to parse identity token")`
- **ctor** `log("Identity token validation error")`
- **ctor** `log("Session token is empty")`
- **ctor** `log("Session token signature verification failed")`
- **ctor** `log("Invalid session token issuer: expected %s, got %s", this.expectedIssuer, claims.issuer)`
- **ctor** `log("Session token missing expiration claim")`
- **ctor** `log("Session token validated successfully")`
- **ctor** `log("Failed to parse session token")`
- **ctor** `log("Session token validation error")`
- **ctor** `parse(accessToken)`
- **ctor** `parse(json)`
- **ctor** `parse(identityToken)`
- **ctor** `parse(sessionToken)`
- **method** `new ReentrantLock()`
- **method** `new SessionTokenClaims()`
- **ctor** `split(" ")`
- **ctor** `supplyAsync(this::fetchJwksFromService)`
- **ctor** `toMillis(1L)`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **method** `IdentityTokenClaims validateIdentityToken(@Nonnull String identityToken)`  
  _public_
- **method** `SessionTokenClaims validateSessionToken(@Nonnull String sessionToken)`  
  _public_
- **method** `JWTClaims validateToken(@Nonnull String accessToken, @Nullable X509Certificate clientCert)`  
  _public_
- **method** `boolean verifySignature(SignedJWT signedJWT, JWKSet jwkSet)`  
  _private_
- **method** `return verifySignature(signedJWT, freshJwkSet)`
- **method** `boolean verifySignatureWithRetry(SignedJWT signedJWT)`  
  _private_

### class `SessionTokenClaims`

```java
static class SessionTokenClaims
```

#### Fields

- `Long expiresAt`  
  _public_
- `Long issuedAt`  
  _public_
- `String issuer`  
  _public_
- `Long notBefore`  
  _public_
- `String subject`  
  _public_

### class `IdentityTokenClaims`

```java
static class IdentityTokenClaims
```

#### Fields

- `Long expiresAt`  
  _public_
- `return false`
- `Long issuedAt`  
  _public_
- `String issuer`  
  _public_
- `Long notBefore`  
  _public_
- `return null`
- `return null`
- `String scope`  
  _public_
- `String subject`  
  _public_
- `return true`
- `String username`  
  _public_

#### Methods / Constructors

- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `fromString(this.subject)`
- **method** `String[] getScopes()`  
  _public_
- **method** `UUID getSubjectAsUUID()`  
  _public_
- **method** `boolean hasScope(@Nonnull String targetScope)`  
  _public_
- **ctor** `split(" ")`

### class `JWTClaims`

```java
static class JWTClaims
```

#### Fields

- `String audience`  
  _public_
- `String certificateFingerprint`  
  _public_
- `Long expiresAt`  
  _public_
- `String ipAddress`  
  _public_
- `Long issuedAt`  
  _public_
- `String issuer`  
  _public_
- `Long notBefore`  
  _public_
- `return null`
- `return null`
- `String subject`  
  _public_
- `String username`  
  _public_

#### Methods / Constructors

- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `fromString(this.subject)`
- **method** `UUID getSubjectAsUUID()`  
  _public_


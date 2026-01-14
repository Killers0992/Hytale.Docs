# server/core/auth/JWTValidator$IdentityTokenClaims.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/auth/JWTValidator$IdentityTokenClaims.java`

## Types

### class `IdentityTokenClaims`

```java
public class IdentityTokenClaims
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


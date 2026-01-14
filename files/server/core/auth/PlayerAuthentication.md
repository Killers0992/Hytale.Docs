# server/core/auth/PlayerAuthentication.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/auth/PlayerAuthentication.java`

## Types

### class `PlayerAuthentication`

```java
public class PlayerAuthentication
```

#### Fields

- `int MAX_REFERRAL_DATA_SIZE`  
  _final_
- `byte[] referralData`  
  _private_
- `HostAddress referralSource`  
  _private_
- `String username`  
  _private_
- `UUID uuid`  
  _private_

#### Methods / Constructors

- **method** `byte[] getReferralData()`  
  _public_
- **method** `HostAddress getReferralSource()`  
  _public_
- **method** `String getUsername()`  
  _public_
- **method** `UUID getUuid()`  
  _public_
- **ctor** `if(this.username == null)`
- **ctor** `if(this.uuid == null)`
- **ctor** `if(referralData != null && referralData.length > 4096)`
- **method** `public PlayerAuthentication()`
- **method** `public PlayerAuthentication(@Nonnull UUID uuid, @Nonnull String username)`
- **method** `void setReferralData(@Nullable byte[] referralData)`  
  _public_
- **method** `void setReferralSource(@Nullable HostAddress referralSource)`  
  _public_
- **method** `void setUsername(@Nonnull String username)`  
  _public_
- **method** `void setUuid(@Nonnull UUID uuid)`  
  _public_
- **method** `new UnsupportedOperationException("Username not set - incomplete authentication")`
- **method** `new UnsupportedOperationException("UUID not set - incomplete authentication")`


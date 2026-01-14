# server/core/auth/EncryptedAuthCredentialStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/auth/EncryptedAuthCredentialStore.java`

## Types

### class `EncryptedAuthCredentialStore`

```java
public class EncryptedAuthCredentialStore implements IAuthCredentialStore /* */
```

#### Fields

- `String accessToken`
- `String ALGORITHM`  
  _final_
- `ByteBuffer buffer`
- `Cipher cipher`
- `Cipher cipher`
- `byte[] ciphertext`
- `byte[] ciphertext`
- `BuilderCodec<StoredCredentials> CREDENTIALS_CODEC`  
  _final_
- `byte[] decrypted`
- `BsonDocument doc`
- `BsonDocument doc`
- `byte[] encrypted`
- `byte[] encrypted`
- `SecretKey encryptionKey`  
  _final_
- `Instant expiresAt`
- `SecretKeyFactory factory`
- `int GCM_IV_LENGTH`  
  _final_
- `int GCM_TAG_LENGTH`  
  _final_
- `UUID hardwareId`
- `byte[] iv`
- `byte[] iv`
- `int KEY_LENGTH`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `Path path`  
  _final_
- `int PBKDF2_ITERATIONS`  
  _final_
- `byte[] plaintext`
- `UUID profile`  
  _private_
- `UUID profileUuid`
- `String refreshToken`
- `ByteBuffer result`
- `byte[] SALT`  
  _final_
- `PBEKeySpec spec`
- `StoredCredentials stored`
- `StoredCredentials stored`
- `SecretKey tmp`
- `IAuthCredentialStore.OAuthTokens tokens`  
  _private_

#### Methods / Constructors

- **ctor** `accessToken()`
- **ctor** `accessTokenExpiresAt()`
- **ctor** `allocate(iv.length + ciphertext.length)`
- **ctor** `array()`
- **ctor** `build()`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **method** `void clear()`  
  _public_
- **ctor** `decrypt(encrypted)`
- **method** `byte[] decrypt(@Nonnull byte[] encrypted)`  
  _private_
- **ctor** `deleteIfExists(this.path)`
- **ctor** `deriveKey()`
- **method** `SecretKey deriveKey()`  
  _static_
- **ctor** `doFinal(plaintext)`
- **ctor** `doFinal(ciphertext)`
- **ctor** `encode(stored)`
- **ctor** `encrypt(plaintext)`
- **method** `byte[] encrypt(@Nonnull byte[] plaintext)`  
  _private_
- **method** `public EncryptedAuthCredentialStore(@Nonnull Path path)`
- **ctor** `forEnclosingClass()`
- **ctor** `generateSecret(spec)`
- **ctor** `get(iv)`
- **ctor** `get(ciphertext)`
- **ctor** `getBytes(StandardCharsets.UTF_8)`
- **ctor** `getInstance("PBKDF2WithHmacSHA256")`
- **ctor** `getInstance("AES/GCM/NoPadding")`
- **ctor** `getInstance("AES/GCM/NoPadding")`
- **method** `UUID getProfile()`  
  _public_
- **method** `IAuthCredentialStore.OAuthTokens getTokens()`  
  _public_
- **ctor** `getUUID()`
- **ctor** `if(this.encryptionKey == null)`
- **ctor** `if(hardwareId == null)`
- **ctor** `if(decrypted == null)`
- **ctor** `if(doc == null)`
- **ctor** `if(stored != null)`
- **ctor** `if(this.encryptionKey == null)`
- **ctor** `if(encrypted == null)`
- **ctor** `if(this.encryptionKey == null)`
- **ctor** `if(this.encryptionKey == null || encrypted.length < 12)`
- **ctor** `load()`
- **method** `void load()`  
  _private_
- **ctor** `log("Cannot derive encryption key - encrypted storage will not persist credentials")`
- **ctor** `log("Failed to derive encryption key")`
- **ctor** `log("Failed to decrypt credentials from %s - file may be corrupted or from different hardware", this.path)`
- **ctor** `log("Failed to parse credentials from %s", this.path)`
- **ctor** `log("Loaded encrypted credentials from %s", this.path)`
- **ctor** `log("Failed to load encrypted credentials from %s", this.path)`
- **ctor** `log("Cannot save credentials - no encryption key available")`
- **ctor** `log("Failed to encrypt credentials")`
- **ctor** `log("Failed to save encrypted credentials to %s", this.path)`
- **ctor** `log("Encryption failed")`
- **ctor** `log("Decryption failed")`
- **ctor** `log("Failed to delete encrypted credentials file %s", this.path)`
- **ctor** `nextBytes(iv)`
- **ctor** `OAuthTokens(null, null, null)`
- **ctor** `OAuthTokens(stored.accessToken, stored.refreshToken, stored.expiresAt)`
- **ctor** `OAuthTokens(null, null, null)`
- **ctor** `put(iv)`
- **ctor** `put(ciphertext)`
- **ctor** `readAllBytes(this.path)`
- **ctor** `readFromBytes(decrypted)`
- **ctor** `refreshToken()`
- **method** `void save()`  
  _private_
- **ctor** `save()`
- **ctor** `save()`
- **method** `void setProfile(@Nullable UUID uuid)`  
  _public_
- **method** `void setTokens(@Nonnull IAuthCredentialStore.OAuthTokens tokens)`  
  _public_
- **method** `new StoredCredentials()`
- **ctor** `wrap(encrypted)`
- **ctor** `write(this.path, encrypted, new java.nio.file.OpenOption[0])`
- **ctor** `writeToBytes(doc)`

### class `StoredCredentials`

```java
static class StoredCredentials
```

#### Fields

- `String accessToken`
- `Instant expiresAt`
- `UUID profileUuid`
- `String refreshToken`


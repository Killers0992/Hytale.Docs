# server/core/auth/CertificateUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/auth/CertificateUtil.java`

## Types

### class `CertificateUtil`

```java
public class CertificateUtil
```

#### Fields

- `byte[] aBytes`
- `String actualFingerprint`
- `String base64`
- `byte[] bBytes`
- `byte[] certBytes`
- `return false`
- `return false`
- `return false`
- `byte[] hash`
- `HytaleLogger LOGGER`  
  _final_
- `boolean matches`
- `return matches`
- `return null`
- `return null`
- `MessageDigest sha256`

#### Methods / Constructors

- **method** `return base64UrlEncode(hash)`
- **method** `String base64UrlEncode(byte[] input)`  
  _static_
- **ctor** `catch(NoSuchAlgorithmException e)`
- **ctor** `catch(CertificateEncodingException e)`
- **method** `String computeCertificateFingerprint(@Nonnull X509Certificate certificate)`  
  _static_
- **ctor** `computeCertificateFingerprint(clientCert)`
- **ctor** `digest(certBytes)`
- **ctor** `encodeToString(input)`
- **ctor** `forEnclosingClass()`
- **ctor** `getBytes(StandardCharsets.UTF_8)`
- **ctor** `getBytes(StandardCharsets.UTF_8)`
- **ctor** `getEncoded()`
- **ctor** `getInstance("SHA-256")`
- **ctor** `if(clientCert == null)`
- **ctor** `if(actualFingerprint == null)`
- **ctor** `if(!matches)`
- **ctor** `if(a == null || b == null)`
- **ctor** `isEqual(aBytes, bBytes)`
- **ctor** `log("SHA-256 algorithm not available")`
- **ctor** `log("Failed to encode certificate")`
- **ctor** `log("No client certificate present in mTLS connection - rejecting token")`
- **ctor** `log("Failed to compute client certificate fingerprint")`
- **ctor** `log("Certificate fingerprint mismatch! JWT: %s, Actual: %s", jwtFingerprint, actualFingerprint)`
- **ctor** `log("Certificate binding validated successfully")`
- **ctor** `replace("=", "")`
- **ctor** `return(a == b)`
- **ctor** `timingSafeEquals(jwtFingerprint, actualFingerprint)`
- **method** `boolean timingSafeEquals(String a, String b)`  
  _static_
- **method** `boolean validateCertificateBinding(@Nullable String jwtFingerprint, @Nullable X509Certificate clientCert)`  
  _static_


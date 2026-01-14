# server/core/asset/common/CommonAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/common/CommonAsset.java`

## Types

### class `CommonAsset`

```java
abstract class CommonAsset implements NetworkSerializable<Asset> /* */
```

#### Fields

- `CommonAsset asset`
- `WeakReference<CompletableFuture<byte[]>> blob`  
  _transient_
- `Asset cached`
- `return cached`
- `SoftReference<Asset> cachedPacket`  
  _transient_
- `return false`
- `return false`
- `CompletableFuture<byte[]> future`
- `return future`
- `String hash`  
  _final_
- `int HASH_LENGTH`  
  _final_
- `Pattern HASH_PATTERN`  
  _final_
- `String name`  
  _final_
- `Asset packet`
- `return packet`
- `int result`
- `return result`
- `return true`

#### Methods / Constructors

- **method** `new Asset(this.hash, this.name)`
- **method** `public CommonAsset(@Nonnull String name, @Nullable byte[] bytes)`
- **method** `public CommonAsset(@Nonnull String name, @Nonnull String hash, @Nullable byte[] bytes)`
- **ctor** `compile("^[A-Fa-f0-9]{64}$")`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(asset.hash)`
- **ctor** `get()`
- **ctor** `get()`
- **method** `CompletableFuture<byte[]> getBlob()`  
  _public_
- **ctor** `getBlob0()`
- **method** `CompletableFuture<byte[]> getBlob0()`  
  _abstract_
- **method** `String getHash()`  
  _public_
- **method** `String getName()`  
  _public_
- **ctor** `hash(bytes)`
- **method** `String hash(byte[] bytes)`  
  _static_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **ctor** `if(future == null)`
- **ctor** `replaceBackslashWithForwardSlash(name)`
- **ctor** `replaceBackslashWithForwardSlash(name)`
- **ctor** `sha256(bytes)`
- **ctor** `toLowerCase()`
- **method** `Asset toPacket()`  
  _public_
- **method** `String toString()`  
  _public_


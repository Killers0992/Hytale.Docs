# codec/VersionedExtraInfo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/VersionedExtraInfo.java`

## Types

### class `VersionedExtraInfo`

```java
public class VersionedExtraInfo extends ExtraInfo /* */
```

#### Fields

- `ExtraInfo delegate`  
  _final_
- `int version`  
  _final_

#### Methods / Constructors

- **method** `void addUnknownKey(@Nonnull String key)`  
  _public_
- **ctor** `addUnknownKey(key)`
- **method** `void appendDetailsTo(@Nonnull StringBuilder sb)`  
  _public_
- **ctor** `appendDetailsTo(sb)`
- **method** `boolean consumeIgnoredUnknownKey(@Nonnull RawJsonReader reader)`  
  _public_
- **ctor** `consumeIgnoredUnknownKey(reader)`
- **method** `boolean consumeIgnoredUnknownKey(@Nonnull String key)`  
  _public_
- **ctor** `consumeIgnoredUnknownKey(key)`
- **method** `CodecStore getCodecStore()`  
  _public_
- **ctor** `getCodecStore()`
- **method** `int getKeysSize()`  
  _public_
- **ctor** `getKeysSize()`
- **method** `int getLegacyVersion()`  
  _public_
- **ctor** `getLegacyVersion()`
- **method** `Object> getMetadata()`
- **ctor** `getMetadata()`
- **method** `List<String> getUnknownKeys()`  
  _public_
- **ctor** `getUnknownKeys()`
- **method** `ValidationResults getValidationResults()`  
  _public_
- **ctor** `getValidationResults()`
- **method** `int getVersion()`  
  _public_
- **method** `void ignoreUnusedKey(String key)`  
  _public_
- **ctor** `ignoreUnusedKey(key)`
- **method** `String peekKey()`  
  _public_
- **ctor** `peekKey()`
- **method** `String peekKey(char separator)`  
  _public_
- **ctor** `peekKey(separator)`
- **method** `void popIgnoredUnusedKey()`  
  _public_
- **ctor** `popIgnoredUnusedKey()`
- **method** `void popKey()`  
  _public_
- **ctor** `popKey()`
- **method** `void pushIntKey(int key)`  
  _public_
- **ctor** `pushIntKey(key)`
- **method** `void pushIntKey(int key, RawJsonReader reader)`  
  _public_
- **ctor** `pushIntKey(key, reader)`
- **method** `void pushKey(String key)`  
  _public_
- **ctor** `pushKey(key)`
- **method** `void pushKey(String key, RawJsonReader reader)`  
  _public_
- **ctor** `pushKey(key, reader)`
- **method** `void readUnknownKey(@Nonnull RawJsonReader reader)`  
  _public_
- **ctor** `readUnknownKey(reader)`
- **method** `public VersionedExtraInfo(int version, ExtraInfo delegate)`


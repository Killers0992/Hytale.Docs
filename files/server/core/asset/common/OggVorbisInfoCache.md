# server/core/asset/common/OggVorbisInfoCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/common/OggVorbisInfoCache.java`

## Types

### class `OggVorbisInfoCache`

```java
public class OggVorbisInfoCache
```

#### Fields

- `CommonAsset asset`
- `CommonAsset asset`
- `ByteBuf b`
- `int channels`
- `int channels`  
  _final_
- `double duration`
- `double duration`  
  _final_
- `int end`
- `long granule`
- `int headerType`
- `int i`
- `int id`
- `OggVorbisInfo info`
- `OggVorbisInfo info`
- `OggVorbisInfo info`
- `return info`
- `OggVorbisInfo info`
- `return info`
- `OggVorbisInfo info`
- `return info`
- `int j`
- `int len`
- `HytaleLogger LOGGER`  
  _final_
- `String name`
- `return null`
- `int sampleRate`
- `int sampleRate`  
  _final_
- `OggVorbisInfo> vorbisFiles`

#### Methods / Constructors

- **ctor** `completedFuture(info)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(info)`
- **ctor** `for(int j = Math.max(0, len - 14)`
- **ctor** `forEnclosingClass()`
- **method** `CompletableFuture<OggVorbisInfo> get(String name)`  
  _static_
- **ctor** `get(name)`
- **method** `CompletableFuture<OggVorbisInfo> get(@Nonnull CommonAsset asset)`  
  _static_
- **ctor** `get(name)`
- **method** `return get0(asset)`
- **method** `return get0(asset)`
- **method** `CompletableFuture<OggVorbisInfo> get0(@Nonnull CommonAsset asset)`  
  _static_
- **ctor** `getByName(name)`
- **ctor** `getByName(name)`
- **ctor** `getIntLE(id + 12)`
- **ctor** `getLongLE(j + 6)`
- **ctor** `getName()`
- **method** `OggVorbisInfo getNow(String name)`  
  _static_
- **method** `OggVorbisInfo getNow(@Nonnull CommonAsset asset)`  
  _static_
- **ctor** `getUnsignedByte(id + 11)`
- **ctor** `getUnsignedByte(j + 5)`
- **ctor** `if(i == -1)`
- **ctor** `if(id < 0 || id + 16 > len)`
- **ctor** `if(sampleRate > 0)`
- **ctor** `if(j == -1)`
- **ctor** `if(granule >= 0L)`
- **method** `new IllegalArgumentException("Vorbis id header not found")`
- **method** `void invalidate(String name)`  
  _static_
- **ctor** `join()`
- **ctor** `join()`
- **method** `new OggVorbisInfo(channels, sampleRate, duration)`
- **ctor** `OggVorbisInfo(int channels, int sampleRate, double duration)`
- **ctor** `put(name, info)`
- **ctor** `readableBytes()`
- **ctor** `release()`
- **ctor** `remove(name)`
- **ctor** `thenApply(bytes -> { /* */ ByteBuf b = Unpooled.wrappedBuffer(bytes)`
- **method** `String toString()`  
  _public_
- **ctor** `while(i <= end)`

### class `OggVorbisInfo`

```java
static class OggVorbisInfo
```

#### Fields

- `int channels`  
  _final_
- `double duration`  
  _final_
- `int sampleRate`  
  _final_

#### Methods / Constructors

- **ctor** `OggVorbisInfo(int channels, int sampleRate, double duration)`
- **method** `String toString()`  
  _public_


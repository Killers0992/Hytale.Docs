# server/core/asset/common/BlockyAnimationCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/common/BlockyAnimationCache.java`

## Types

### class `BlockyAnimationCache`

```java
public class BlockyAnimationCache
```

#### Fields

- `BlockyAnimation animationData`
- `BlockyAnimation animationData`
- `BlockyAnimation animationData`
- `return animationData`
- `BlockyAnimation animationData`
- `return animationData`
- `BlockyAnimation> animations`
- `CommonAsset asset`
- `CommonAsset asset`
- `BuilderCodec<BlockyAnimation> CODEC`  
  _final_
- `int duration`  
  _private_
- `ExtraInfo extraInfo`
- `double FRAMES_PER_SECOND`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `String name`
- `BlockyAnimation newAnimationData`
- `return newAnimationData`
- `return null`
- `RawJsonReader reader`
- `String str`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `catch(IOException e)`
- **ctor** `completedFuture(animationData)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(animationData)`
- **ctor** `decodeJson(reader, extraInfo)`
- **ctor** `forEnclosingClass()`
- **ctor** `fromJsonString(str)`
- **method** `CompletableFuture<BlockyAnimation> get(String name)`  
  _static_
- **ctor** `get(name)`
- **method** `CompletableFuture<BlockyAnimation> get(@Nonnull CommonAsset asset)`  
  _static_
- **ctor** `get(name)`
- **ctor** `get()`
- **method** `return get0(asset)`
- **method** `return get0(asset)`
- **method** `CompletableFuture<BlockyAnimation> get0(@Nonnull CommonAsset asset)`  
  _static_
- **ctor** `getByName(name)`
- **ctor** `getByName(name)`
- **method** `int getDurationFrames()`  
  _public_
- **method** `double getDurationMillis()`  
  _public_
- **method** `double getDurationSeconds()`  
  _public_
- **ctor** `getName()`
- **method** `BlockyAnimation getNow(String name)`  
  _static_
- **method** `BlockyAnimation getNow(@Nonnull CommonAsset asset)`  
  _static_
- **method** `void invalidate(String name)`  
  _static_
- **ctor** `join()`
- **ctor** `join()`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **ctor** `put(name, newAnimationData)`
- **ctor** `remove(name)`
- **ctor** `sneakyThrow(e)`
- **ctor** `thenApply(bytes -> { /* */ String str = new String(bytes, StandardCharsets.UTF_8)`
- **method** `String toString()`  
  _public_

### class `BlockyAnimation`

```java
static class BlockyAnimation
```

#### Fields

- `BuilderCodec<BlockyAnimation> CODEC`  
  _final_
- `int duration`  
  _private_
- `double FRAMES_PER_SECOND`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `int getDurationFrames()`  
  _public_
- **method** `double getDurationMillis()`  
  _public_
- **method** `double getDurationSeconds()`  
  _public_
- **method** `String toString()`  
  _public_


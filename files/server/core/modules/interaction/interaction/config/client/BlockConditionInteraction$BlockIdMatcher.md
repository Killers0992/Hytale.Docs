# server/core/modules/interaction/interaction/config/client/BlockConditionInteraction$BlockIdMatcher.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/BlockConditionInteraction$BlockIdMatcher.java`

## Types

### class `BlockIdMatcher`

```java
public class BlockIdMatcher implements NetworkSerializable<BlockIdMatcher> /* */
```

#### Fields

- `BuilderCodec<BlockIdMatcher> CODEC`  
  _static_
- `String id`  
  _protected_
- `BlockIdMatcher packet`
- `return packet`
- `String state`  
  _protected_
- `String tag`  
  _protected_
- `int tagIndex`  
  _protected_

#### Methods / Constructors

- **method** `new BlockIdMatcher()`
- **ctor** `build()`
- **ctor** `getOrCreateTagIndex(blockIdMatcher.tag)`
- **method** `BlockIdMatcher toPacket()`  
  _public_
- **method** `String toString()`  
  _public_


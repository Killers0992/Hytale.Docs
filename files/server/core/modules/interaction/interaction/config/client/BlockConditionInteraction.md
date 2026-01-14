# server/core/modules/interaction/interaction/config/client/BlockConditionInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/BlockConditionInteraction.java`

## Types

### class `BlockConditionInteraction`

```java
public class BlockConditionInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `BlockConditionInteraction.BlockIdMatcher block`  
  _protected_
- `RotationTuple blockRotation`
- `BlockType blockType`
- `WorldChunk chunk`
- `BuilderCodec<BlockConditionInteraction> CODEC`  
  _final_
- `BuilderCodec<BlockIdMatcher> CODEC`  
  _static_
- `BuilderCodec<BlockMatcher> CODEC`  
  _static_
- `AssetExtraInfo.Data data`
- `BlockFace face`
- `BlockFace face`  
  _protected_
- `int i`
- `String id`  
  _protected_
- `Item itemType`
- `BlockMatcher[] matchers`  
  _private_
- `BlockFace newFace`
- `boolean ok`
- `com.hypixel.hytale.protocol.BlockConditionInteraction p`
- `com.hypixel.hytale.protocol.BlockIdMatcher packet`
- `return packet`
- `com.hypixel.hytale.protocol.BlockMatcher packet`
- `return packet`
- `Rotation pitch`
- `String state`
- `String state`  
  _protected_
- `boolean staticFace`  
  _protected_
- `String tag`  
  _protected_
- `int tagIndex`  
  _protected_
- `Int2ObjectMap<IntSet> tags`
- `BlockFace transformedFace`
- `Rotation yaw`

#### Methods / Constructors

- **ctor** `BlockConditionInteraction()`
- **ctor** `BlockIdMatcher()`
- **ctor** `BlockMatcher()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `doInteraction(context, world, targetBlock, face)`
- **method** `void doInteraction(@Nonnull InteractionContext context, @Nonnull World world, @Nonnull Vector3i targetBlock, @Nonnull BlockFace face)`  
  _private_
- **ctor** `for(BlockMatcher matcher : this.matchers)`
- **ctor** `for(int i = 0; i < this.matchers.length; i++)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getBlockType(targetBlock)`
- **ctor** `getData()`
- **ctor** `getItem()`
- **ctor** `getOrCreateTagIndex(blockIdMatcher.tag)`
- **ctor** `getRotation(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `getStateForBlock(blockType)`
- **ctor** `getTags()`
- **ctor** `if(itemType == null)`
- **ctor** `if(matcher.face != BlockFace.None)`
- **ctor** `if(!matcher.staticFace)`
- **ctor** `if(matcher.block != null)`
- **ctor** `if(matcher.block.state != null)`
- **ctor** `if(matcher.block.tag != null)`
- **ctor** `if(ok)`
- **ctor** `if(this.matchers != null)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `pitch()`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **ctor** `toPacket()`
- **method** `com.hypixel.hytale.protocol.BlockIdMatcher toPacket()`  
  _public_
- **method** `com.hypixel.hytale.protocol.BlockMatcher toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toProtocolFace(newFace)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `yaw()`

### class `BlockIdMatcher`

```java
static class BlockIdMatcher implements NetworkSerializable<com.hypixel.hytale.protocol.BlockIdMatcher> /* */
```

#### Fields

- `BuilderCodec<BlockIdMatcher> CODEC`  
  _static_
- `String id`  
  _protected_
- `com.hypixel.hytale.protocol.BlockIdMatcher packet`
- `return packet`
- `String state`  
  _protected_
- `String tag`  
  _protected_
- `int tagIndex`  
  _protected_

#### Methods / Constructors

- **ctor** `BlockIdMatcher()`
- **ctor** `build()`
- **ctor** `getOrCreateTagIndex(blockIdMatcher.tag)`
- **method** `com.hypixel.hytale.protocol.BlockIdMatcher toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

### class `BlockMatcher`

```java
static class BlockMatcher implements NetworkSerializable<com.hypixel.hytale.protocol.BlockMatcher> /* */
```

#### Fields

- `BlockConditionInteraction.BlockIdMatcher block`  
  _protected_
- `BuilderCodec<BlockMatcher> CODEC`  
  _static_
- `BlockFace face`  
  _protected_
- `com.hypixel.hytale.protocol.BlockMatcher packet`
- `return packet`
- `boolean staticFace`  
  _protected_

#### Methods / Constructors

- **ctor** `BlockMatcher()`
- **ctor** `build()`
- **method** `com.hypixel.hytale.protocol.BlockMatcher toPacket()`  
  _public_
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_


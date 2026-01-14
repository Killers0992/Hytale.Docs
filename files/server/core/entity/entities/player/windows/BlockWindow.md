# server/core/entity/entities/player/windows/BlockWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/windows/BlockWindow.java`

## Types

### class `BlockWindow`

```java
abstract class BlockWindow extends Window /* */ implements ValidatedWindow /* */ implements ValidatedWindow /* */
```

#### Fields

- `BlockType blockType`  
  _protected_
- `BlockType currentBlockType`
- `Item currentItem`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `float MAX_DISTANCE`  
  _final_
- `double maxDistance`  
  _private_
- `double maxDistanceSqr`  
  _private_
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`
- `int rotationIndex`  
  _final_
- `Store<EntityStore> store`
- `TransformComponent transformComponent`
- `World world`
- `WorldChunk worldChunk`
- `int x`  
  _final_
- `int y`  
  _final_
- `int z`  
  _final_

#### Methods / Constructors

- **method** `public BlockWindow(@Nonnull WindowType windowType, int x, int y, int z, int rotationIndex, @Nonnull BlockType blockType)`
- **method** `BlockType getBlockType()`  
  _public_
- **ctor** `getBlockType(this.x, this.y, this.z)`
- **ctor** `getItem()`
- **method** `double getMaxDistance()`  
  _public_
- **ctor** `getPlayerRef()`
- **ctor** `getReference()`
- **method** `int getRotationIndex()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **method** `int getX()`  
  _public_
- **method** `int getY()`  
  _public_
- **method** `int getZ()`  
  _public_
- **ctor** `if(playerRef == null)`
- **ctor** `if(ref == null)`
- **method** `void setMaxDistance(double maxDistance)`  
  _public_
- **ctor** `super(windowType)`
- **method** `boolean validate()`  
  _public_


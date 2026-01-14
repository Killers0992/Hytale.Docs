# builtin/adventure/teleporter/component/Teleporter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/teleporter/component/Teleporter.java`

## Types

### class `Teleporter`

```java
public class Teleporter implements Component<ChunkStore> /* */
```

#### Fields

- `BuilderCodec<Teleporter> CODEC`  
  _final_
- `return false`
- `boolean isCustomName`  
  _private_
- `return null`
- `String ownedWarp`  
  _private_
- `byte relativeMask`  
  _private_
- `Warp targetWarp`
- `Teleporter teleporter`
- `return teleporter`
- `Transform teleportTransform`
- `Transform teleportTransform`
- `Transform transform`  
  _private_
- `return true`
- `String warp`  
  _private_
- `String warpNameWordListKey`  
  _private_
- `World world`
- `UUID worldUuid`  
  _private_

#### Methods / Constructors

- **ctor** `applyMaskedRelativeTransform(teleportTransform, this.relativeMask, currentPosition, currentRotation, blockPosition)`
- **ctor** `applyMaskedRelativeTransform(teleportTransform, this.relativeMask, currentPosition, currentRotation, blockPosition)`
- **ctor** `build()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `Teleporter> getComponentType()`
- **method** `String getOwnedWarp()`  
  _public_
- **method** `byte getRelativeMask()`  
  _public_
- **ctor** `getTeleporterComponentType()`
- **method** `Transform getTransform()`  
  _public_
- **method** `String getWarp()`  
  _public_
- **method** `WordList getWarpNameWordList()`  
  _public_
- **method** `String getWarpNameWordListKey()`  
  _public_
- **ctor** `getWordList(this.warpNameWordListKey)`
- **ctor** `getWorld(this.worldUuid)`
- **method** `UUID getWorldUuid()`  
  _public_
- **method** `boolean hasOwnedWarp()`  
  _public_
- **ctor** `if(this.transform != null)`
- **ctor** `if(this.worldUuid != null)`
- **ctor** `if(this.transform != null)`
- **ctor** `if(this.worldUuid != null)`
- **ctor** `if(world != null)`
- **ctor** `if(this.relativeMask != 0)`
- **ctor** `if(this.relativeMask != 0)`
- **method** `boolean isCustomName()`  
  _public_
- **method** `boolean isValid()`  
  _public_
- **method** `void setIsCustomName(boolean customName)`  
  _public_
- **method** `void setOwnedWarp(String ownedWarp)`  
  _public_
- **method** `void setRelativeMask(byte relativeMask)`  
  _public_
- **method** `void setTransform(@Nullable Transform transform)`  
  _public_
- **method** `void setWarp(@Nullable String warp)`  
  _public_
- **method** `void setWarpNameWordListKey(String warpNameWordListKey)`  
  _public_
- **method** `void setWorldUuid(@Nullable UUID worldUuid)`  
  _public_
- **method** `new Teleport(world, teleportTransform)`
- **method** `new Teleport(world, this.transform)`
- **method** `new Teleport(teleportTransform)`
- **method** `new Teleport(this.transform)`
- **method** `new Teleporter()`
- **method** `Teleport toTeleport(@Nonnull Vector3d currentPosition, @Nonnull Vector3f currentRotation, @Nonnull Vector3i blockPosition)`  
  _public_


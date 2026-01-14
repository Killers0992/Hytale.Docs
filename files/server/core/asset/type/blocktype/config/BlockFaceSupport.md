# server/core/asset/type/blocktype/config/BlockFaceSupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/BlockFaceSupport.java`

## Types

### class `BlockFaceSupport`

```java
public class BlockFaceSupport implements NetworkSerializable<BlockFaceSupport> /* */
```

#### Fields

- `BlockFaceSupport ALL`  
  _final_
- `return ALL`
- `BuilderCodec<BlockFaceSupport> CODEC`  
  _final_
- `String faceType`  
  _protected_
- `Vector3i[] filler`  
  _protected_
- `Vector3i[] filler`
- `Vector3i fillerVector`
- `String FULL_SUPPORTING_FACE`  
  _final_
- `int j`
- `BlockFaceSupport protocolBlockFaceSupport`
- `return protocolBlockFaceSupport`
- `Vector3i[] rotatedFiller`

#### Methods / Constructors

- **method** `new BlockFaceSupport()`
- **method** `public BlockFaceSupport(String faceType, Vector3i[] filler)`
- **method** `new BlockFaceSupport(original.faceType, rotatedFiller)`
- **method** `new BlockFaceSupport()`
- **method** `public BlockFaceSupport()`
- **ctor** `build()`
- **ctor** `for(int j = 0; j < this.filler.length; j++)`
- **method** `String getFaceType()`  
  _public_
- **method** `Vector3i[] getFiller()`  
  _public_
- **ctor** `if(this.filler != null)`
- **method** `boolean providesSupportFromFiller(Vector3i filler)`  
  _public_
- **method** `BlockFaceSupport rotate(@Nonnull BlockFaceSupport original, @Nonnull Rotation rotationYaw, @Nonnull Rotation rotationPitch, @Nonnull Rotation roll)`  
  _static_
- **method** `BlockFaceSupport toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new Vector3i(fillerVector.x, fillerVector.y, fillerVector.z)`


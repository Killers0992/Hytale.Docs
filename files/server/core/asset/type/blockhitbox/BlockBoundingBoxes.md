# server/core/asset/type/blockhitbox/BlockBoundingBoxes.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blockhitbox/BlockBoundingBoxes.java`

## Types

### class `BlockBoundingBoxes`

```java
public class BlockBoundingBoxes implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, BlockBoundingBoxes>>, NetworkSerializable<Hitbox[]> /* */
```

#### Fields

- `Hitbox[] arr`
- `return arr`
- `BlockBoundingBoxes>> ASSET_STORE`
- `return ASSET_STORE`
- `Box[] baseDetailBoxes`  
  _protected_
- `Box boundingBox`  
  _protected_
- `return box`
- `Box box`
- `BlockBoundingBoxes> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String DEFAULT`  
  _final_
- `int DEFAULT_ID`  
  _final_
- `Box[] detailBoxes`
- `Box[] detailBoxes`  
  _protected_
- `Hitbox[] EMPTY_HITBOXES`  
  _final_
- `return EMPTY_HITBOXES`
- `return false`
- `int i`
- `int i`
- `int i`
- `String id`  
  _protected_
- `Box[] newDetailBoxes`
- `Rotation pitch`
- `boolean protrudesUnitBox`  
  _transient_
- `Rotation roll`
- `int ROTATIONS`  
  _final_
- `double t`
- `double t`
- `double t`
- `double t`
- `double t`
- `double t`
- `return true`
- `BlockBoundingBoxes UNIT_BOX`  
  _final_
- `double UNIT_BOX_MAXIMUM_EXTENT`  
  _final_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `RotatedVariantBoxes variant`
- `RotatedVariantBoxes[] variants`  
  _transient_
- `Rotation yaw`

#### Methods / Constructors

- **method** `new BlockBoundingBoxes("Full", 0.0D, 1.0D)`
- **method** `public BlockBoundingBoxes(String id, double min, double max)`
- **method** `new BlockBoundingBoxes(id, 0.0D, 1.0D)`
- **method** `public BlockBoundingBoxes()`
- **method** `new Box()`
- **ctor** `build()`
- **method** `boolean containsPosition(double x, double y, double z)`  
  _public_
- **ctor** `containsPosition(x, y, z)`
- **ctor** `for(RotationTuple tuple : RotationTuple.VALUES)`
- **ctor** `for(int i = 0; i < this.baseDetailBoxes.length; i++)`
- **ctor** `for(int i = 0; i < detailBoxes.length; i++)`
- **ctor** `for(int i = 0; i < boxes.length;)`
- **ctor** `for(Box detailBox : this.detailBoxes)`
- **method** `RotatedVariantBoxes get(@Nonnull Rotation yaw, @Nonnull Rotation pitch, @Nonnull Rotation roll)`  
  _public_
- **method** `RotatedVariantBoxes get(int index)`  
  _public_
- **method** `BlockBoundingBoxes> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `BlockBoundingBoxes>> getAssetStore()`
- **ctor** `getAssetStore(BlockBoundingBoxes.class)`
- **method** `Box getBoundingBox()`  
  _public_
- **method** `Box[] getDetailBoxes()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getMaximumExtent()`
- **ctor** `getRotated(this, yaw, pitch, roll)`
- **method** `RotatedVariantBoxes getRotated(@Nonnull BlockBoundingBoxes boxes, @Nonnull Rotation rotationYaw, @Nonnull Rotation rotationPitch, @Nonnull Rotation rotationRoll)`  
  _static_
- **method** `BlockBoundingBoxes getUnitBoxFor(String id)`  
  _static_
- **method** `boolean hasDetailBoxes()`  
  _public_
- **ctor** `if(this.baseDetailBoxes != null)`
- **ctor** `if(boxes == null || boxes.length == 0)`
- **ctor** `if(boxes.length == 1)`
- **ctor** `normalize()`
- **ctor** `pitch()`
- **ctor** `processConfig()`
- **method** `void processConfig()`  
  _protected_
- **method** `boolean protrudesUnitBox()`  
  _public_
- **ctor** `return(this.detailBoxes.length > 1)`
- **ctor** `roll()`
- **method** `Box rotate(@Nonnull Box box, @Nonnull Rotation rotationYaw, @Nonnull Rotation rotationPitch, @Nonnull Rotation rotationRoll)`  
  _static_
- **ctor** `rotate180X(box)`
- **method** `void rotate180X(@Nonnull Box box)`  
  _static_
- **ctor** `rotate180Y(box)`
- **method** `void rotate180Y(@Nonnull Box box)`  
  _static_
- **ctor** `rotate180Z(box)`
- **method** `void rotate180Z(@Nonnull Box box)`  
  _static_
- **ctor** `rotate270X(box)`
- **method** `void rotate270X(@Nonnull Box box)`  
  _static_
- **ctor** `rotate270Y(box)`
- **method** `void rotate270Y(@Nonnull Box box)`  
  _static_
- **ctor** `rotate270Z(box)`
- **method** `void rotate270Z(@Nonnull Box box)`  
  _static_
- **ctor** `rotate90X(box)`
- **method** `void rotate90X(@Nonnull Box box)`  
  _static_
- **ctor** `rotate90Y(box)`
- **method** `void rotate90Y(@Nonnull Box box)`  
  _static_
- **ctor** `rotate90Z(box)`
- **method** `void rotate90Z(@Nonnull Box box)`  
  _static_
- **method** `new RotatedVariantBoxes(newDetailBoxes)`
- **method** `public RotatedVariantBoxes(@Nullable Box[] boxes)`
- **ctor** `switch(rotationRoll)`
- **ctor** `switch(rotationPitch)`
- **ctor** `switch(rotationYaw)`
- **method** `Hitbox[] toPacket()`  
  _public_
- **ctor** `toPacket(this.baseDetailBoxes[i])`
- **method** `String toString()`  
  _public_
- **ctor** `union(boxes[i])`
- **ctor** `yaw()`

### class `RotatedVariantBoxes`

```java
static class RotatedVariantBoxes
```

#### Fields

- `Box boundingBox`  
  _protected_
- `Box box`
- `Box[] detailBoxes`  
  _protected_
- `return false`
- `int i`
- `return true`

#### Methods / Constructors

- **method** `new Box()`
- **method** `boolean containsPosition(double x, double y, double z)`  
  _public_
- **ctor** `containsPosition(x, y, z)`
- **ctor** `for(int i = 0; i < boxes.length;)`
- **ctor** `for(Box detailBox : this.detailBoxes)`
- **method** `Box getBoundingBox()`  
  _public_
- **method** `Box[] getDetailBoxes()`  
  _public_
- **method** `boolean hasDetailBoxes()`  
  _public_
- **ctor** `if(boxes == null || boxes.length == 0)`
- **ctor** `if(boxes.length == 1)`
- **ctor** `return(this.detailBoxes.length > 1)`
- **method** `public RotatedVariantBoxes(@Nullable Box[] boxes)`
- **ctor** `union(boxes[i])`


# server/core/asset/type/fluid/DefaultFluidTicker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/fluid/DefaultFluidTicker.java`

## Types

### class `DefaultFluidTicker`

```java
public class DefaultFluidTicker extends FluidTicker /* */
```

#### Fields

- `BlockType block`
- `BlockType blockBelow`
- `int blockIdBelow`
- `BlockType> blockMap`
- `BlockSection blockSectionBelow`
- `int blockToPlace`
- `String blockToPlace`  
  _private_
- `int blockToPlaceIndex`  
  _private_
- `int blockX`
- `int blockZ`
- `boolean changed`
- `int childFillLevel`
- `BuilderCodec<DefaultFluidTicker> CODEC`  
  _final_
- `BuilderCodec<FluidCollisionConfig> CODEC`  
  _final_
- `Int2ObjectMap<FluidCollisionConfig> collisionMap`  
  _transient_
- `Int2ObjectOpenHashMap<FluidCollisionConfig> collisionMap`
- `FluidCollisionConfig config`
- `FluidCollisionConfig config`
- `int destFiller`
- `byte fillLevel`
- `Fluid fluidBelow`
- `int fluidBelowId`
- `return fluidId`
- `byte fluidLevelBelow`
- `Fluid> fluidMap`
- `FluidSection fluidSectionBelow`
- `int i`
- `int index`
- `DefaultFluidTicker INSTANCE`  
  _final_
- `boolean isDifferentSection`
- `boolean isDifferentSectionBelow`
- `int MAX_DROP_DISTANCE`  
  _final_
- `Vector2i offset`
- `int offsets`
- `BlockSection otherBlockSection`
- `int otherFluidId`
- `FluidSection otherFluidSection`
- `boolean placeFluid`  
  _public_
- `FluidCollisionConfig> rawCollisionMap`
- `int rotationIndex`
- `int soundEvent`
- `String soundEvent`  
  _private_
- `int soundEventIndex`  
  _private_
- `BlockType sourceBlock`
- `int sourceFiller`
- `int sourceRotationIndex`
- `String spreadFluid`  
  _private_
- `Fluid spreadFluid`
- `int spreadFluidId`  
  _private_
- `int spreadFluidId`
- `int spreadId`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `new DefaultFluidTicker()`
- **ctor** `emptyMap()`
- **method** `boolean executeCollision(@Nonnull World world, @Nonnull FluidTicker.Accessor accessor, @Nonnull FluidSection fluidSection, BlockSection blockSection, @Nonnull FluidCollisionConfig config, int blockX, int blockY, int blockZ)`  
  _static_
- **ctor** `for(int i = 0; i < ORTO_OFFSETS.length; i++)`
- **ctor** `get(worldX, worldY - 1, worldZ)`
- **ctor** `get(fluidBelowId)`
- **ctor** `get(otherFluidId)`
- **ctor** `getAsset(fluidBelowId)`
- **ctor** `getAsset(blockIdBelow)`
- **ctor** `getAsset(spreadId)`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getBlockIdOrUnknown(this.blockToPlace, "Unknown block type %s", new Object[] { this.blockToPlace })`
- **ctor** `getBlockToPlaceIndex()`
- **method** `int getBlockToPlaceIndex()`  
  _public_
- **method** `Int2ObjectMap<FluidCollisionConfig> getCollisionMap()`  
  _public_
- **ctor** `getFiller(worldX, worldY, worldZ)`
- **ctor** `getFiller(blockX, worldY, blockZ)`
- **ctor** `getFluidId(worldX, worldY - 1, worldZ)`
- **ctor** `getFluidId(blockX, worldY, blockZ)`
- **ctor** `getFluidLevel(worldX, worldY - 1, worldZ)`
- **ctor** `getFluidLevel(blockX, worldY, blockZ)`
- **ctor** `getIndex(this.spreadFluid)`
- **ctor** `getIndex(this.soundEvent)`
- **ctor** `getRotationIndex(worldX, worldY, worldZ)`
- **ctor** `getRotationIndex(blockX, worldY, blockZ)`
- **ctor** `getSoundEventIndex()`
- **method** `int getSoundEventIndex()`  
  _public_
- **ctor** `getSpreadFluidId(fluidId)`
- **ctor** `getSpreadFluidId(fluidId)`
- **method** `int getSpreadFluidId(int fluidId)`  
  _private_
- **ctor** `getSpreadOffsets(blockMap, accessor, fluidSection, blockSection, worldX, worldY, worldZ, ORTO_OFFSETS, fluidId, 5)`
- **ctor** `if(changed)`
- **ctor** `if(fluidBelowId == 0)`
- **ctor** `if(spreadFluidId != fluidId)`
- **ctor** `if(otherFluidId != 0 && otherFluidId != spreadFluidId)`
- **ctor** `if(childFillLevel == 0)`
- **ctor** `if(blockToPlace != Integer.MIN_VALUE)`
- **ctor** `if(this.spreadFluidId == 0)`
- **ctor** `if(this.spreadFluid != null)`
- **ctor** `if(this.collisionMap == null)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `if(this.blockToPlaceIndex == Integer.MIN_VALUE && this.blockToPlace != null)`
- **ctor** `if(this.soundEventIndex == Integer.MIN_VALUE && this.soundEvent != null)`
- **ctor** `isSameChunkSection(worldX, worldY, worldZ, blockX, worldY, blockZ)`
- **method** `boolean isSelfFluid(int selfFluidId, int otherFluidId)`  
  _public_
- **ctor** `setBlock(blockX, blockY, blockZ, blockToPlace)`
- **ctor** `setTicking(worldX, worldY - 1, worldZ, true)`
- **ctor** `setTicking(blockX, worldY, blockZ, true)`
- **ctor** `setTickingSurrounding(accessor, blockSection, blockX, blockY, blockZ)`
- **method** `BlockTickStrategy spread(@Nonnull World world, long tick, @Nonnull FluidTicker.Accessor accessor, @Nonnull FluidSection fluidSection, BlockSection blockSection, @Nonnull Fluid fluid, int fluidId, byte fluidLevel, int worldX, int worldY, int worldZ)`  
  _protected_

### class `FluidCollisionConfig`

```java
static class FluidCollisionConfig
```

#### Fields

- `String blockToPlace`  
  _private_
- `int blockToPlaceIndex`  
  _private_
- `BuilderCodec<FluidCollisionConfig> CODEC`  
  _final_
- `boolean placeFluid`  
  _public_
- `String soundEvent`  
  _private_
- `int soundEventIndex`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getBlockIdOrUnknown(this.blockToPlace, "Unknown block type %s", new Object[] { this.blockToPlace })`
- **method** `int getBlockToPlaceIndex()`  
  _public_
- **ctor** `getIndex(this.soundEvent)`
- **method** `int getSoundEventIndex()`  
  _public_
- **ctor** `if(this.blockToPlaceIndex == Integer.MIN_VALUE && this.blockToPlace != null)`
- **ctor** `if(this.soundEventIndex == Integer.MIN_VALUE && this.soundEvent != null)`


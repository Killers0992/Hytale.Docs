# server/core/universe/world/worldmap/provider/chunk/ImageBuilder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldmap/provider/chunk/ImageBuilder.java`

## Types

### class `ImageBuilder`

```java
class ImageBuilder
```

#### Fields

- `int a`  
  _public_
- `float ambient`
- `int b`  
  _public_
- `int biomeTintB`
- `int biomeTintG`
- `float biomeTintMultiplier`
- `int biomeTintR`
- `BlockType block`
- `int blockId`
- `int blockId`
- `int blockPixelHeight`
- `int blockPixelWidth`
- `int blockPixelX`
- `int blockPixelZ`
- `int[] blockSamples`  
  _final_
- `int blockStepX`  
  _final_
- `int blockStepZ`  
  _final_
- `int blockY`
- `int blockY`
- `ChunkColumn chunkColumn`
- `int chunkY`
- `int chunkYGround`
- `float depthMultiplier`
- `float dhdx`
- `float dhdx1`
- `float dhdx2`
- `float dhdz`
- `float dhdz1`
- `float dhdz2`
- `float dy`
- `CompletableFuture<Void> east`
- `short east`
- `Environment environment`
- `int environmentId`
- `int environmentId`
- `int[] environmentSamples`  
  _final_
- `Fluid fluid`
- `Fluid fluid`
- `int fluidBottom`
- `short fluidDepth`
- `short fluidDepth`
- `short[] fluidDepthSamples`  
  _final_
- `int fluidId`
- `int fluidId`
- `int[] fluidSamples`  
  _final_
- `FluidSection fluidSection`
- `FluidSection fluidSection`
- `FluidSection[] fluidSections`  
  _private_
- `int fluidTop`
- `int g`  
  _public_
- `boolean hasTint`
- `short height`
- `short height`
- `short[] heightSamples`  
  _final_
- `int i`
- `MapImage image`  
  _final_
- `float imageToSampleRatioHeight`
- `float imageToSampleRatioWidth`
- `long index`  
  _final_
- `float invL`
- `float invS`
- `int ix`
- `int ix`
- `int ix`
- `int iz`
- `int iz`
- `int iz`
- `int j`
- `int j`
- `break label83`
- `break label84`
- `float lambert`
- `float lx`
- `int maxBlockY`
- `int maxBlockY`
- `int minBlockY`
- `int minBlockY`
- `short[] neighborHeightSamples`  
  _final_
- `int neighbourStartIndex`
- `Fluid nextFluid`
- `int nextFluidId`
- `CompletableFuture<Void> north`
- `short north`
- `CompletableFuture<Void> northeast`
- `short northEast`
- `CompletableFuture<Void> northwest`
- `short northWest`
- `return null`
- `float nx`
- `Color outColor`  
  _final_
- `com.hypixel.hytale.protocol.Color partcileColor`
- `com.hypixel.hytale.protocol.Color particleColor`
- `int r`  
  _public_
- `int sampleHeight`  
  _final_
- `int sampleIndex`
- `int sampleIndex`
- `int sampleWidth`  
  _final_
- `int sampleX`
- `int sampleZ`
- `Ref<ChunkStore> sectionRef`
- `int selfTintB`
- `int selfTintG`
- `int selfTintR`
- `float shade`
- `CompletableFuture<Void> south`
- `short south`
- `CompletableFuture<Void> southeast`
- `short southEast`
- `CompletableFuture<Void> southwest`
- `short southWest`
- `return this`
- `return this`
- `int tint`
- `int tint`
- `int tintColorB`
- `int tintColorB`
- `int tintColorG`
- `int tintColorG`
- `int tintColorR`
- `int tintColorR`
- `int[] tintSamples`  
  _final_
- `com.hypixel.hytale.protocol.Color[] tintUp`
- `float u`
- `float ud`
- `float v`
- `float vd`
- `com.hypixel.hytale.protocol.Color waterTint`
- `CompletableFuture<Void> west`
- `short west`
- `World world`  
  _final_
- `WorldChunk worldChunk`  
  _private_
- `WorldChunk worldChunk`
- `WorldChunk worldChunk`
- `WorldChunk worldChunk`
- `WorldChunk worldChunk`
- `WorldChunk worldChunk`
- `WorldChunk worldChunk`
- `WorldChunk worldChunk`
- `WorldChunk worldChunk`
- `int x`
- `int x`
- `int x`
- `int x`
- `int x`
- `int x`
- `int x`
- `int x`
- `int x`
- `int y`
- `int z`
- `int z`
- `int z`
- `int z`
- `int z`
- `int z`
- `int z`
- `int z`
- `int z`

#### Methods / Constructors

- **method** `CompletableFuture<ImageBuilder> build(long index, int imageWidth, int imageHeight, World world)`  
  _static_
- **ctor** `chunkCoordinate(height)`
- **method** `new Color()`
- **method** `CompletableFuture<ImageBuilder> fetchChunk()`  
  _private_
- **ctor** `for(int y = 0; y < 10; y++)`
- **ctor** `for(int ix = 0; ix < this.sampleWidth; ix++)`
- **ctor** `for(int ix = 0; ix < this.sampleWidth; ix++)`
- **ctor** `for(int iz = 0; iz < this.sampleHeight; iz++)`
- **ctor** `for(int iz = 0; iz < this.sampleHeight; iz++)`
- **ctor** `for(int ix = 0; ix < this.sampleWidth; ix++)`
- **ctor** `for(int j = 0; j < this.sampleHeight; j++)`
- **ctor** `for(int blockY = maxBlockY; blockY >= minBlockY;)`
- **ctor** `for(int blockY = maxBlockY; blockY >= minBlockY; blockY--)`
- **ctor** `for(int iz = 0; iz < this.sampleHeight; iz++)`
- **ctor** `for(int i = 0; i < this.image.width; i++)`
- **ctor** `for(int j = 0; j < this.image.height; j++)`
- **method** `ImageBuilder generateImageAsync()`  
  _private_
- **ctor** `getAsset(fluidId)`
- **ctor** `getAsset(nextFluidId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(environmentId)`
- **ctor** `getAsset(fluidId)`
- **ctor** `getBlock(x, height, z)`
- **ctor** `getBlockColor(blockId, tint, this.outColor)`
- **method** `void getBlockColor(int blockId, int biomeTintColor, @Nonnull Color outColor)`  
  _static_
- **ctor** `getEnvironment(x, fluidTop, z)`
- **ctor** `getFluidColor(fluidId, environmentId, fluidDepth, this.outColor)`
- **method** `void getFluidColor(int fluidId, int environmentId, int fluidDepth, @Nonnull Color outColor)`  
  _static_
- **ctor** `getFluidId(x, blockY, z)`
- **ctor** `getFluidId(x, blockY, z)`
- **ctor** `getHeight(x, z)`
- **ctor** `getHeight(x, z)`
- **ctor** `getHeight(x, z)`
- **ctor** `getHeight(x, z)`
- **ctor** `getHeight(x, z)`
- **ctor** `getHeight(x, z)`
- **ctor** `getHeight(x, z)`
- **ctor** `getHeight(x, z)`
- **ctor** `getHeight(x, z)`
- **method** `MapImage getImage()`  
  _public_
- **method** `long getIndex()`  
  _public_
- **ctor** `getParticleColor()`
- **ctor** `getParticleColor()`
- **ctor** `getSection(y)`
- **ctor** `getTint(x, z)`
- **ctor** `getTintUp()`
- **ctor** `getWaterTint()`
- **ctor** `if(fluidId == 0)`
- **ctor** `if(nextFluidId != fluidId)`
- **ctor** `if(height < 0 || blockId == 0)`
- **ctor** `if(height < 320)`
- **ctor** `if(fluidId != 0)`
- **ctor** `if(particleColor != null && biomeTintMultiplier < 1.0F)`
- **ctor** `if(waterTint != null)`
- **ctor** `if(partcileColor != null)`
- **method** `public ImageBuilder(long index, int imageWidth, int imageHeight, World world)`
- **method** `new MapImage(imageWidth, imageHeight, new int[imageWidth * imageHeight])`
- **ctor** `max(1, 32 / this.image.width)`
- **ctor** `max(1, 32 / this.image.height)`
- **ctor** `max(1, this.image.width / this.sampleWidth)`
- **ctor** `max(1, this.image.height / this.sampleHeight)`
- **ctor** `max(0.0F, nx * lx + ny * ly + nz * lz)`
- **ctor** `maxBlock(chunkY)`
- **ctor** `min(32, this.image.width)`
- **ctor** `min(32, this.image.height)`
- **ctor** `min(1.0F, 1.0F / fluidDepth)`
- **ctor** `multiply(shade)`
- **method** `void multiply(float value)`  
  _public_
- **ctor** `pack()`
- **method** `int pack()`  
  _public_
- **ctor** `packImageData(i, j)`
- **ctor** `packImageData(i, j)`
- **method** `void packImageData(int ix, int iz)`  
  _private_
- **method** `CompletableFuture<ImageBuilder> sampleNeighborsSync()`  
  _private_
- **ctor** `shadeFromHeights(blockPixelX, blockPixelZ, blockPixelWidth, blockPixelHeight, height, north, south, west, east, northWest, northEast, southWest, southEast)`
- **method** `float shadeFromHeights(int blockPixelX, int blockPixelZ, int blockPixelWidth, int blockPixelHeight, short height, short north, short south, short west, short east, short northWest, short northEast, short southWest, short southEast)`  
  _static_
- **ctor** `thenApply(v -> this)`
- **ctor** `while(chunkY >= 0 && chunkY >= chunkYGround)`
- **ctor** `while(chunkY >= 0 && chunkY >= chunkYGround)`

### class `Color`

```java
static class Color
```

#### Fields

- `int a`  
  _public_
- `int b`  
  _public_
- `int g`  
  _public_
- `int r`  
  _public_

#### Methods / Constructors

- **method** `void multiply(float value)`  
  _public_
- **method** `int pack()`  
  _public_


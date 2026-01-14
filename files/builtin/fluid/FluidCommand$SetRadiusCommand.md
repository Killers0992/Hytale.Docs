# builtin/fluid/FluidCommand$SetRadiusCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/fluid/FluidCommand$SetRadiusCommand.java`

## Types

### class `SetRadiusCommand`

```java
public class SetRadiusCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3i blockTarget`
- `ChunkStore chunkStore`
- `int cx`
- `int cy`
- `int cz`
- `Integer finalLevel`
- `RequiredArg<Fluid> fluid`  
  _final_
- `Fluid fluid`
- `FluidSection fluidSection`
- `int index`
- `RequiredArg<Integer> level`  
  _final_
- `Integer level`
- `int maxCX`
- `int maxCY`
- `int maxCZ`
- `int maxX`
- `int maxY`
- `int maxZ`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK`  
  _final_
- `Message MESSAGE_COMMANDS_SET_UNKNOWN_FLUID`  
  _final_
- `int minCX`
- `int minCY`
- `int minCZ`
- `int minX`
- `int minY`
- `int minZ`
- `RelativeIntPosition offset`
- `Vector3i pos`
- `RequiredArg<Integer> radius`  
  _final_
- `Integer radius`
- `int relMaxX`
- `< relMaxX`
- `int relMaxY`
- `< relMaxY`
- `int relMaxZ`
- `< relMaxZ`
- `int relMinX`
- `int relMinY`
- `int relMinZ`
- `ChunkSection sectionComp`
- `Store<ChunkStore> sectionStore`
- `OptionalArg<RelativeIntPosition> targetOffset`  
  _final_
- `WorldChunk worldChunk`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `chunkCoordinate(minX)`
- **ctor** `chunkCoordinate(maxX)`
- **ctor** `chunkCoordinate(minY)`
- **ctor** `chunkCoordinate(maxY)`
- **ctor** `chunkCoordinate(minZ)`
- **ctor** `chunkCoordinate(maxZ)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(int cx = minCX; cx <= maxCX; cx++)`
- **ctor** `for(int cz = minCZ; cz <= maxCZ; cz++)`
- **ctor** `for(int cy = minCY; cy <= maxCY; cy++)`
- **ctor** `for(int y = relMinY; y < relMaxY; y++)`
- **ctor** `for(int z = relMinZ; z < relMaxZ; z++)`
- **ctor** `for(int x = relMinX; x < relMaxX; x++)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getChunkStore()`
- **ctor** `if(blockTarget == null)`
- **ctor** `if(fluid == null)`
- **ctor** `indexBlock(x, y, z)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `markNeedsSaving()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SET_UNKNOWN_FLUID)`
- **method** `public SetRadiusCommand()`
- **ctor** `setTicking(pos.x, pos.y, pos.z, true)`
- **ctor** `super("setradius", "Changes the fluid at the player position in a given radius")`
- **ctor** `thenAcceptAsync(section -> { /* */ Store<ChunkStore> sectionStore = section.getStore()`
- **ctor** `translation("server.commands.set.unknownFluid")`
- **ctor** `translation("server.commands.errors.playerNotLookingAtBlock")`
- **ctor** `withOptionalArg("offset", "", ArgTypes.RELATIVE_BLOCK_POSITION)`

